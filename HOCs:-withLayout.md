1. Tài liệu tìm hiểu về HOC trong React:

 - https://reactjs.org/docs/higher-order-components.html
 - https://medium.com/@soorajchandran/introduction-to-higher-order-components-hoc-in-react-383c9343a3aa

2. Tại sao cần viết HOC: withLayout

 - Ý tưởng ban đầu: withLayout là 1 wrapper dùng để tái sử dụng code layout giữa các page trong 1 webapp
```
|                   |                                               |  
|                   |                                               |
|  Left Section     |     Content Section ( HomePage,AboutPage,...) |  Right Section
|  (menu, logo,...) |    ( import Home from "./page/home )          |  ( Recent blog, active user,...)
|                   |                                               |
```
 - Lợi ích đem lai:

    - Tái sử dụng code: từ giờ ta chỉ cần triển khai các phần content section ( nội dung của các page ) và không cần phải quan tâm về các vấn đề: content sẽ được đặt ở đâu trên bố cục trang, tương quan về layout content với các thành phần khác trong trang, ...
    - "Chia để trị", "Chuyên môn hoá": Vì chỉ có 1 thằng đứng ra quản lý bô cục layout toàn cục của toàn bộ webapp nên khi ta dễ dàng: update, fix bug, responsive cho toàn bộ bố cục web app mà chỉ cần update code của 1 file duy nhất (withLayout)

3. Bài học rút ra:
 > Trong các flow hoạt đông của toàn trang web luôn luôn có 1 thằng (gọi là service manager ) để quản lý tất cả các logic về 1 vấn đề chuyên biệt nào đó ( ở ví dụ này chính là vấn đề về Global Layout)
