# PHIẾU BÀI TẬP 01 - ANSWERS
# PHẦN A - KIỂM TRA ĐỌC HIỂU
## CÂU A1 - HTTP & Browser
### Khi gõ https://shopee.vn và nhấn Enter:
1. Trình duyệt kiểm tra DNS Cache.
2. Nếu chưa có thì gửi DNS Lookup để tìm IP của shopee.vn.
3. Thiết lập kết nối TCP đến server.
4. Nếu là HTTPS thì thực hiện SSL/TLS Handshake.
5. Trình duyệt gửi HTTP Request.
6. Server trả vè HTTP Response.
7. Browser tải file HTML.
8. Parse HTML thành DOM Trê.
9. Tải thêm CSS, JavaScript, ảnh...
10. Render giao diện hiển thị ra hình ảnh.
(Nguồn tham chiếu: File 01_introduction_html_universe.md phần mở đầu)

### Tab Network trong DevTools hiển thị:
- Danh sách request
- File tải về (HTML, CSS, JS, ảnh...)
- Status Code
- Load Time
- Size
- Waterfall loading
- Headers/Response 

* Screenshot minh họa: screenshots/a1-network.png
(Nguồn tham chiếu: File 01_introduction_html_unverse.md phần 4.3 - Developer Tools)

## CÂU A2 - Semantic HTML
### Lỗi semantic:
1. Dùng div cho header thay vì header
2. Dùng div cho menu thay vì nav
3. Dùng div cho sản phẩm thay vì article
4. Dùng div title thay vì h1 hoặc h2
5. Ảnh không có alt
6. Footer dùng div thay vì footer

### Code sửa:
```html
<header>
    <h1>Shop TLU</h1>
    <nav>
        <a href="/">Trang chủ</a>
        <a href="/products">Sản phẩm</a>
    </nav>
</header>

<main>
    <article>
        <h2>iPhone 16 Pro</h2>
        <p>25.990.000đ</p>
        <img src="iphone.jpg" alt="iPhone 16 Pro">
    </article>
</main>

<footer>
    © 2026 ShopTLU
</footer>
```
(Nguồn tham chiếu: File 04_visible_part_html.md)

## CÂU A3 - Block vs Inline
### Kết quả hiển thị:
Hộp 1
Text A Text B
Hộp 2 
Text C Text D
Hộp 3

### Giải thích:
- `<div>` là block element nên chiếm cả dòng và tự xuống dòng.
- `<span>` và `<strong>` là inline element nên nằm cùng dòng.

(Nguồn tham chiếu: File 04_visible_part_html.md phần Block vs Inline)

## CÂU A4 - Table
### Sự khác nhau giữa `<thead>`, `<tbody>`, `<tfoot>`:
- thead: phần đầu bảng, tiêu đề cột
- tbody: phần giữa, dữ liệu chính
- tfoot: phần cuối bảng, tổng kết

### Không nên dùng table làm layout vì:
- Code khó đọc và khó bảo trì
- Tốc độ tải trang chậm
- SEO không tốt
- Khả năng truy cập kém
- Layout cứng nhắc

(Nguồn tham chiếu: File 05_tables_hyperlinks.md)

# PHẦN B - THỰC HÀNH CODE
# CÂU B4 - Phân tích website
## 3 thẻ semantic:
- `<header>`: nằm ở phần đầu trang, chứa logo, thanh tìm kiếm và menu
- `<nav>`: nằm trong header, chứa các link điều hướng 
- `<footer>`: nằm ở cuối trang web, chứa thông tin liên hệ, chính sách,...

## 2 lỗi semantic:
- Dùng `<div>` thay vì `<section>` cho khu vực nội dung
- Dùng `<div>` thay vì `<article>` cho sản phẩm

## Table:
- Table hiển thị hướng dẫn chọn size quần
- Có dùng `<thead>`, `<tbody>`

## Form:
- action: /search
- method: get
- input types: type = "button"

# PHẦN C - SUY LUẬN 
## CÂU C1 - Thiết kế cấu trúc
```
<!-- Header: chứa logo + menu -->
<header>
    <nav> <!-- nav vì đây là khu vực điều hướng -->
        <a href="/">Trang chủ</a>
        <a href="#">Điện thoại</a>
        <a href="#">Liên hệ</a>
    </nav>
</header>
```
<!-- Breadcrumb -->
```
<nav aria-label="breadcrumb"> <!-- nav vì điều hướng -->
    <ol> <!-- ol vì có thứ tự -->
        <li><a href="/">Trang chủ</a></li>
        <li><a href="#">Điện thoại</a></li>
        <li>iPhone 16</li>
    </ol>
</nav>

<main>

    <!-- Khu vực sản phẩm -->
    <section> <!-- section vì nhóm nội dung chính -->
        
        <!-- Ảnh sản phẩm -->
        <article> <!-- article vì là nội dung độc lập -->
            <figure> <!-- figure để chứa ảnh -->
                <img src="image1.jpg" alt="Ảnh sản phẩm">
                <figcaption>Ảnh chính</figcaption>
            </figure>
        </article>


        <!-- Thông tin sản phẩm -->
        <article> <!-- article vì nội dung độc lập -->
            <h1>iPhone 16</h1>
            <p>Giá: <strong>25.990.000đ</strong></p>
            <p>⭐⭐⭐⭐⭐</p>
            <p>Mô tả sản phẩm...</p>
        </article>

    </section>

    <!-- Thông số kỹ thuật -->
    <section>
        <h2>Thông số kỹ thuật</h2>
        <table>
            <thead>
                <tr>
                    <th>Thông số</th>
                    <th>Chi tiết</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Pin</td>
                    <td>4000mAh</td>
                </tr>
            </tbody>
        </table>
    </section>

    <!-- Đánh giá -->
    <section>
        <h2>Đánh giá</h2>
        <article>
            <p>Người dùng A: Sản phẩm tốt</p>
        </article>
    </section>

    <!-- Sidebar -->
    <aside> <!-- aside vì nội dung phụ -->
        <h3>Sản phẩm tương tự</h3>
        <p>iPhone 15</p>
    </aside>

</main>
```
<!-- Footer -->
```
<footer>
    <p>&copy; 2026 Shop</p>
</footer>
```
## CÂU C2 - So sánh và tranh luận
## C2 — So sánh & Tranh luận
Việc sử dụng thẻ `<div>` cho mọi thành phần thay vì semantic HTML là một cách làm nhanh nhưng không tối ưu. 
Thứ nhất, về SEO, các công cụ tìm kiếm như Google dựa vào cấu trúc HTML để hiểu nội dung trang web. Khi sử dụng các thẻ semantic như `<header>`, `<article>`, `<section>`, trình duyệt và công cụ tìm kiếm có thể xác định rõ đâu là nội dung chính, đâu là phần phụ. Nếu chỉ dùng `<div>`, toàn bộ trang sẽ thiếu ngữ nghĩa, làm giảm khả năng xếp hạng tìm kiếm.
Thứ hai, về accessibility (khả năng truy cập), các công nghệ hỗ trợ như screen reader sử dụng semantic HTML để đọc nội dung cho người khiếm thị. Nếu không có semantic, trải nghiệm người dùng sẽ kém đi đáng kể.
Ví dụ cụ thể: một trang tin tức sử dụng `<article>` cho mỗi bài viết sẽ giúp Google hiểu đó là nội dung chính, từ đó cải thiện SEO tốt hơn so với việc dùng `<div>`.
Tuy nhiên, trong một số trường hợp, `<div>` vẫn phù hợp, ví dụ khi dùng để tạo layout đơn giản hoặc nhóm các phần tử mà không cần ý nghĩa đặc biệt.
Tóm lại, semantic HTML không chỉ giúp code rõ ràng hơn mà còn cải thiện SEO và trải nghiệm người dùng, vì vậy nên ưu tiên sử dụng thay vì lạm dụng `<div>`.

# PHẦN D - Video thực hành OBS
Link video: https://youtu.be/u-UYmjph6vw