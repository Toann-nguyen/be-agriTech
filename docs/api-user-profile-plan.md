# Kế hoạch phát triển API User Profile

## 1. Tóm tắt (Summary)
Bản kế hoạch này mô tả cách xây dựng các API quản lý thông tin cá nhân (Profile) cho người dùng trong module `user`. Bao gồm hai tính năng chính: Lấy thông tin cá nhân hiện tại (`GET /profile`) và Cập nhật thông tin cá nhân (`PUT /profile`). 

## 2. Kết quả tìm kiếm (Search Results)
- Codebase hiện tại đang sử dụng Prisma (`schema.prisma` đã định nghĩa model `User` có các trường như `name`, `gender`, `photo`, `countryId`).
- `ActivityLog` đã được setup để tracking tự động cho các action (`EnumActivityLogAction.userUpdateProfile`).
- Controller `user.user.controller.ts` hiện tại chỉ có API `DELETE /delete/self`. Cần bổ sung thêm Endpoint cho Profile vào đây.
- Các Service/DTO phục vụ Update Profile có thể chưa hoàn chỉnh, cần tạo mới các file DTO như `user.update-profile.request.dto.ts`.

## 3. System Flow (ASCII Diagram)

```text
  [Client]                       [UserUserController]                 [UserService]                       [Database]
     |                                   |                                  |                                  |
     | GET/PUT /user/profile             |                                  |                                  |
     |---------------------------------->|                                  |                                  |
     | (AuthJwtAccessProtected)          |                                  |                                  |
     |                                   |                                  |                                  |
     |                                   |--- updateProfile(data, userId)-->|                                  |
     |                                   |                                  |----- Update User Info ---------->|
     |                                   |                                  |                                  |
     |                                   |                                  |<---- Return updated User --------|
     |                                   |                                  |                                  |
     |                                   |<-- Return mapped MapOne(user) ---|                                  |
     |<-- Return Success Response -------|                                  |                                  |
     |  + Create Self ActivityLog        |                                  |                                  |
```

## 4. Chi tiết triển khai

### Bước 1: Định nghĩa Request DTO & Response
- Tạo file: `src/modules/user/dtos/request/user.update-profile.request.dto.ts`
- Sử dụng class-validator/Zod (tuỳ convention hiện tại) để validate các field:
  - `name` (string, optional)
  - `gender` (EnumUserGender, optional)
  - (`countryId` nếu cần thiết cập nhật location)

### Bước 2: Cập nhật UserService
- Thêm function `profile(userId: string)` để lấy toàn bộ thông tin profile.
- Thêm function `updateProfile(userId: string, data: UserUpdateProfileRequestDto)` để gọi `prisma.user.update()`.
- Return về theo chuẩn interface `IResponseReturn` kèm `metadataActivityLog` để ActivityLog decorator track được thay đổi (ví dụ: `oldName`, `newName`).

### Bước 3: Cập nhật UserUserController
- Thêm endpoint `@Get('/profile')`.
- Thêm endpoint `@Put('/profile')`.
- Trang bị các Decorator bắt buộc:
  - `@UserProtected()`
  - `@AuthJwtAccessProtected()`
  - `@ActivityLog(EnumActivityLogAction.userUpdateProfile)` cho lệnh Cập nhật.
- Áp dụng `@Response()` transformer để đồng bộ cấu trúc response chung.

### Bước 4: Viết Document (Swagger/TSDoc)
- Định nghĩa Swagger Doc tại `src/modules/user/docs/user.user.doc.ts` cho `UserProfile` và `UserUpdateProfile`.

## 5. Trade-offs (Các hướng tiếp cận)
- **Tiếp cận 1: Update tất cả field trong 1 endpoint (PUT /profile)**
  - *Pros:* Code đơn giản, client chỉ gọi 1 API.
  - *Cons:* Khó kiểm soát validation đặc thù (như đổi avatar riêng, hay update số điện thoại riêng biệt).
- **Tiếp cận 2: Tách nhỏ endpoint (Patch /profile/name, Patch /profile/avatar)** 
  - *Pros:* Quản lý chặt chẽ hơn, ActivityLog bóc tách rõ ràng.
  - *Cons:* Cần viết nhiều endpoint/dto.
=> **Đề xuất:** Dùng Cách 1 (PUT) cho các field thông tin text cơ bản (name, gender), các logic nhạy cảm như (Phone, Email, Password, Photo) tách API riêng tư do codebase đã có `UserMobileNumber` mapping phức tạp.

## 6. Common Pitfalls (Lưu ý quan trọng)
- **Activity Log Missing Metadata**: Nếu update không set `metadataActivityLog` trong `IResponseReturn`, thì sau này admin xem lịch sử sẽ không rõ user đã sửa field nào (chỉ báo là Update Profile).
- **Security**: Không bao giờ expose `password` hay `passwordHistories` khi GET profile. Luôn map qua một DTO ẩn giấu các trường nhạy cảm (thường dùng hàm serialize trong `UserUtil` hoặc `@Exclude()`).
- **Cache Invalidation**: Nếu hệ thống có Redis caching/ETag cho user, cần đảm bảo xóa cache tương ứng sau khi Update Profile thành công.
