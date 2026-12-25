<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="utf-8">
    <title>Giới thiệu bản thân</title>
    <style>
        body {
            font-family: Arial, Helvetica, sans-serif;
            margin: 24px;
            line-height: 1.6;
        }

        h1 {
            color: #1d4ed8;
            font-family: Arial, Helvetica, sans-serif;
            text-align: center;
        }

        table {
            width: 60%;
            border-collapse: collapse;
            margin-top: 12px;
        }

        th, td {
            border: 1px solid #333333;
            padding: 8px 12px;
            text-align: left;
        }

        th {
            background-color: #e8eefc;
        }

        /* Căn giữa cột Điểm mục tiêu (cột thứ 2) */
        th:nth-child(2),
        td:nth-child(2) {
            text-align: center;
        }

        .noi-bat {
            background-color: #fef9c3;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <h1>Trang Giới Thiệu Cá Nhân</h1>

    <p>
        Xin chào! Tôi là <strong>Mai Hải Đăng</strong>, học sinh lớp <strong>12B2</strong>,
        trường <em>THPT Lê Thị Pha</em>.
    </p>

    <hr>

    <h2>Sở thích cá nhân</h2>
    <ul>
        <li>Đọc sách khoa học và công nghệ</li>
        <li>Lập trình web</li>
        <li>Chơi cầu lông</li>
    </ul>

    <h2>Bảng điểm mục tiêu</h2>
    <table>
        <thead>
            <tr>
                <th>Môn học</th>
                <th>Điểm mục tiêu</th>
            </tr>
        </thead>
        <tbody>
            <tr class="noi-bat">
                <td>Tin học</td>
                <td>9.5</td>
            </tr>
            <tr>
                <td>Toán</td>
                <td>9.0</td>
            </tr>
            <tr>
                <td>Tiếng Anh</td>
                <td>8.5</td>
            </tr>
        </tbody>
    </table>

    <h2>Hình ảnh và liên kết</h2>
    <img src="anh-dai-dien.jpg" alt="Ảnh đại diện học sinh" width="220">
    <p>
        Xem thêm thông tin tại:
        <a href="https://example.com" target="_blank">Cổng thông tin học tập</a>
    </p>
</body>
</html>
