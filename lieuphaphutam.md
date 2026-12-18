---
layout: page
title: "Liệu pháp hút áp lực âm là gì?"
---

<style>
  html {
    scroll-behavior: smooth;
  }
  /* Thanh tiến trình đọc cố định trên cùng */
  #read-progress-bar {
    position: fixed;
    top: 0;
    left: 0;
    width: 0%;
    height: 4px;
    background: linear-gradient(90deg, #0969da, #2da44e);
    z-index: 9999;
    transition: width 0.1s ease-out;
  }
  .npwt-content {
    line-height: 1.7;
    color: #24292e;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    font-size: 16px;
    overflow-x: hidden;
  }
  .npwt-content h2,
  .npwt-content h3 {
    scroll-margin-top: 20px;
  }
  /* Thanh thông tin & Công cụ hỗ trợ đọc */
  .med-meta-bar {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    padding: 10px 14px;
    background-color: #f6f8fa;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    margin-bottom: 18px;
    font-size: 0.88rem;
    color: #57606a;
  }
  .med-meta-group {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 10px;
  }
  .med-meta-item {
    display: inline-flex;
    align-items: center;
    gap: 5px;
  }
  .med-badge {
    background: #ddf4ff;
    color: #0969da;
    font-weight: 600;
    padding: 2px 9px;
    border-radius: 999px;
    font-size: 0.85rem;
  }
  .reader-tools {
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .reader-tools button {
    min-height: 36px;
    min-width: 40px;
    padding: 5px 12px;
    border: 1px solid #d0d7de;
    background: #ffffff;
    border-radius: 6px;
    cursor: pointer;
    font-weight: 600;
    font-size: 0.85rem;
    color: #24292e;
    -webkit-tap-highlight-color: transparent;
  }
  .reader-tools button:active { background: #eaeef2; }

  /* Hộp giới thiệu nổi bật */
  .npwt-lead {
    font-size: 1.03rem;
    padding: 14px 16px;
    background-color: #f0f7ff;
    border-left: 4px solid #0969da;
    border-radius: 6px;
    margin-bottom: 18px;
  }

  /* Mục lục nhanh (cuộn ngang trên điện thoại) */
  .npwt-toc {
    background: #f6f8fa;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    padding: 12px 14px;
    margin-bottom: 22px;
  }
  .npwt-toc strong {
    display: block;
    margin-bottom: 8px;
    color: #24292e;
    font-size: 0.93rem;
  }
  .npwt-toc-links {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
  .npwt-toc-links a {
    padding: 6px 13px;
    background: #ffffff;
    border: 1px solid #d0d7de;
    border-radius: 999px;
    color: #0969da;
    text-decoration: none;
    font-size: 0.85rem;
    white-space: nowrap;
    -webkit-tap-highlight-color: transparent;
  }
  .npwt-toc-links a:active,
  .npwt-toc-links a:hover {
    background: #0969da;
    color: #ffffff;
    border-color: #0969da;
  }

  /* Lưới thẻ 2 cột & 3 cột */
  .npwt-two-col {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 16px;
    margin: 18px 0;
  }
  .npwt-grid-3 {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 14px;
    margin: 14px 0 22px;
  }
  .npwt-card {
    padding: 16px 18px;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    background: #ffffff;
  }
  .npwt-card-yes { border-top: 4px solid #1a7f37; }
  .npwt-card-no { border-top: 4px solid #cf222e; }
  .npwt-card h3 {
    margin-top: 0;
    margin-bottom: 10px;
    font-size: 1.08rem;
  }
  .npwt-card ul {
    margin: 0;
    padding-left: 20px;
  }

  /* Hộp điểm nhấn */
  .npwt-effect-box {
    padding: 14px 18px;
    background: #dafbe1;
    border-left: 4px solid #1a7f37;
    border-radius: 6px;
    margin: 16px 0;
  }
  .npwt-alert-warning {
    padding: 16px 18px;
    border-radius: 8px;
    margin: 18px 0;
    background-color: #fff8c5;
    border-left: 4px solid #d4a72c;
  }

  /* Quy trình từng bước */
  .npwt-steps {
    list-style: none;
    padding-left: 0;
    margin: 14px 0;
  }
  .npwt-steps li {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    padding: 12px 14px;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    background: #ffffff;
    margin-bottom: 10px;
  }
  .step-badge {
    width: 28px;
    height: 28px;
    border-radius: 50%;
    background: #0969da;
    color: #ffffff;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    font-size: 0.9rem;
    flex-shrink: 0;
    margin-top: 2px;
  }

  /* Hình ảnh phóng to (Lightbox) */
  .npwt-figure {
    text-align: center;
    margin: 16px auto;
    padding: 10px;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    background: #fafbfc;
  }
  .npwt-figure img {
    max-width: 100%;
    height: auto;
    border-radius: 6px;
    display: block;
    margin: 0 auto;
    cursor: zoom-in;
  }
  .npwt-figure figcaption {
    margin-top: 8px;
    font-size: 0.88rem;
    color: #57606a;
    font-weight: 500;
  }
  .zoom-hint {
    font-size: 0.78rem;
    color: #0969da;
    font-weight: 400;
    display: block;
    margin-top: 2px;
  }
  .npwt-fig-ok { border-color: #4ac26b; background-color: #dafbe1; }
  .npwt-fig-err { border-color: #ff8182; background-color: #ffebe9; }

  /* Video responsive */
  .video-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 18px;
    margin: 14px 0 24px;
  }
  .video-wrapper {
    position: relative;
    padding-bottom: 56.25%;
    height: 0;
    overflow: hidden;
    border-radius: 8px;
    background: #000;
  }
  .video-wrapper iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border: 0;
  }
  .video-caption {
    margin-top: 8px;
    font-size: 0.88rem;
    text-align: center;
    color: #57606a;
  }

  /* Lightbox phóng to ảnh */
  #img-lightbox {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.92);
    z-index: 10000;
    align-items: center;
    justify-content: center;
    padding: 12px;
  }
  #img-lightbox img {
    max-width: 100%;
    max-height: 85vh;
    border-radius: 6px;
  }
  #lightbox-close {
    position: fixed;
    top: 12px;
    right: 16px;
    width: 44px;
    height: 44px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.18);
    border: none;
    color: #ffffff;
    font-size: 1.8rem;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    line-height: 1;
  }
  /* Nút cuộn lên đầu trang */
  #back-to-top {
    position: fixed;
    bottom: 20px;
    right: 16px;
    width: 46px;
    height: 46px;
    border-radius: 50%;
    border: none;
    background: #0969da;
    color: #ffffff;
    font-size: 1.25rem;
    cursor: pointer;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.22);
    display: none;
    z-index: 999;
    -webkit-tap-highlight-color: transparent;
  }

  /* Tối ưu riêng cho màn hình điện thoại (<= 600px) */
  @media (max-width: 600px) {
    .npwt-content { font-size: 15.5px; line-height: 1.65; }
    .med-meta-bar { flex-direction: column; align-items: flex-start; padding: 10px 12px; }
    .reader-tools { width: 100%; border-top: 1px solid #d0d7de; padding-top: 8px; }
    .npwt-toc-links { flex-wrap: nowrap; overflow-x: auto; -webkit-overflow-scrolling: touch; padding-bottom: 4px; }
    .npwt-toc-links::-webkit-scrollbar { display: none; }
    .npwt-two-col, .video-grid { grid-template-columns: 1fr; }
    .npwt-grid-3 { grid-template-columns: repeat(2, 1fr); gap: 10px; }
    .npwt-content h2 { font-size: 1.25rem; }
    .npwt-content h3 { font-size: 1.06rem; }
  }

  @media print {
    #read-progress-bar, #back-to-top, .reader-tools, .npwt-toc, .zoom-hint, .video-wrapper {
      display: none !important;
    }
  }
</style>

<div id="read-progress-bar"></div>
<button id="back-to-top" title="Lên đầu trang" aria-label="Lên đầu trang">↑</button>

<!-- Hộp phóng to ảnh -->
<div id="img-lightbox" role="dialog" aria-modal="true" aria-label="Xem ảnh phóng to">
  <button id="lightbox-close" title="Đóng" aria-label="Đóng">×</button>
  <img id="lightbox-img" src="" alt="Ảnh phóng to">
</div>

<div class="npwt-content" id="article-body">

  <!-- Thanh thông tin: Lượt xem, Lượt đọc, Thời gian đọc & Công cụ -->
  <div class="med-meta-bar">
    <div class="med-meta-group">
      <span class="med-meta-item">
        👁️ <strong>Xem:</strong> <span id="page-view-count" class="med-badge">...</span>
      </span>
      <span class="med-meta-item">
        📖 <strong>Đọc:</strong> <span id="page-read-count" class="med-badge">...</span>
      </span>
      <span class="med-meta-item">
        ⏱️ <span id="reading-time" class="med-badge">...</span>
      </span>
    </div>
    <div class="reader-tools" aria-label="Công cụ hỗ trợ đọc">
      <button type="button" id="font-dec" title="Giảm cỡ chữ">A-</button>
      <button type="button" id="font-inc" title="Tăng cỡ chữ">A+</button>
      <button type="button" id="print-btn" title="In hoặc lưu thành PDF">🖨️ In</button>
    </div>
  </div>

  <!-- Giới thiệu tổng quan -->
  <div class="npwt-lead">
    <strong>Liệu pháp hút áp lực âm (NPWT)</strong> là phương pháp điều trị vết thương tiên tiến, sử dụng áp suất âm để tạo môi trường thuận lợi cho quá trình hồi phục mô.
  </div>

  <!-- Mục lục điều hướng nhanh -->
  <nav class="npwt-toc" aria-label="Mục lục nhanh">
    <strong>📌 Đi nhanh đến nội dung (vuốt ngang →):</strong>
    <div class="npwt-toc-links">
      <a href="#tong-quan">1. Tổng quan &amp; Cơ chế</a>
      <a href="#loi-ich">2. Lợi ích</a>
      <a href="#chi-dinh">3. Đối tượng</a>
      <a href="#quy-trinh">4. Quy trình</a>
      <a href="#cham-soc">5. Chăm sóc máy</a>
      <a href="#canh-bao">6. Cảnh báo</a>
      <a href="#luu-y">7. Lưu ý</a>
    </div>
  </nav>

  <!-- PHẦN 1: TỔNG QUAN & CƠ CHẾ -->
  <h2 id="tong-quan">1. Tổng quan và cơ chế hoạt động</h2>
  <p>Hệ thống hoạt động bằng cách đặt <strong>miếng xốp chuyên dụng</strong> lên vết thương, bọc kín bằng <strong>màng dán Opsite</strong> và nối với máy hút áp lực âm qua dây dẫn kín. Máy tạo ra áp suất âm để hút dịch tiết, loại bỏ vi khuẩn và duy trì độ ẩm lý tưởng cho vùng điều trị.</p>

  <figure class="npwt-figure" style="max-width: 680px;">
    <img src="{{ '/assets/img/hethongmay.png' | relative_url }}" alt="Hệ thống máy hút áp lực âm" class="zoomable-img">
    <figcaption>Hình 1: Cấu tạo hệ thống máy hút áp lực âm. <span class="zoom-hint">(Chạm vào ảnh để phóng to)</span></figcaption>
  </figure>

  <h3>Video minh họa: Hệ thống máy hút áp lực âm</h3>
  <div class="video-grid">
    <div>
      <div class="video-wrapper">
        <iframe src="https://www.youtube.com/embed/2-9p-uYjFE4" title="Hệ thống máy hút áp lực âm 1" allowfullscreen></iframe>
      </div>
      <p class="video-caption">Video 1: Tổng quan hệ thống (<a href="https://www.youtube.com/watch?v=2-9p-uYjFE4" target="_blank" rel="noopener">Mở trên YouTube</a>)</p>
    </div>
    <div>
      <div class="video-wrapper">
        <iframe src="https://www.youtube.com/embed/ChYVGQU0oVw" title="Hệ thống máy hút áp lực âm 2" allowfullscreen></iframe>
      </div>
      <p class="video-caption">Video 2: Hướng dẫn thiết lập (<a href="https://www.youtube.com/watch?v=ChYVGQU0oVw" target="_blank" rel="noopener">Mở trên YouTube</a>)</p>
    </div>
  </div>

  <div class="npwt-effect-box">
    <strong>Các tác dụng sinh học chính của liệu pháp:</strong>
    <ul style="margin-top: 6px; margin-bottom: 0; padding-left: 20px;">
      <li>Cải thiện lưu lượng tưới máu cục bộ.</li>
      <li>Tăng sinh mô hạt và tăng tân tạo mạch máu.</li>
      <li>Loại bỏ dịch tiết, dịch viêm và giảm phù nề.</li>
      <li>Giảm sự xâm nhập của vi khuẩn.</li>
    </ul>
  </div>

  <figure class="npwt-figure" style="max-width: 680px;">
    <img src="{{ '/assets/img/coche.png' | relative_url }}" alt="Cơ chế hoạt động của liệu pháp hút áp lực âm" class="zoomable-img">
    <figcaption>Hình 2: Cơ chế hoạt động của liệu pháp hút áp lực âm. <span class="zoom-hint">(Chạm vào ảnh để phóng to)</span></figcaption>
  </figure>

  <div class="video-grid" style="max-width: 640px; margin-left: auto; margin-right: auto;">
    <div>
      <div class="video-wrapper">
        <iframe src="https://www.youtube.com/embed/mm77mbiQPqk" title="Cơ chế hoạt động của liệu pháp hút áp lực âm" allowfullscreen></iframe>
      </div>
      <p class="video-caption">Video minh họa: Cơ chế hoạt động (<a href="https://www.youtube.com/watch?v=mm77mbiQPqk" target="_blank" rel="noopener">Mở trên YouTube</a>)</p>
    </div>
  </div>

  <hr>

  <!-- PHẦN 2: LỢI ÍCH -->
  <h2 id="loi-ich">2. Lợi ích của liệu pháp hút áp lực âm</h2>
  <ul>
    <li><strong>Kiểm soát nhiễm trùng:</strong> Loại bỏ dịch viêm, dịch tiết và mủ hiệu quả.</li>
    <li><strong>Thúc đẩy tái tạo mô:</strong> Tạo môi trường ẩm tối ưu giúp vết thương mau lành.</li>
    <li><strong>Tăng cường lưu thông máu:</strong> Cải thiện tuần hoàn đến vùng tổn thương.</li>
    <li><strong>Giảm khó chịu:</strong> Giảm sưng, viêm và đau cho người bệnh.</li>
    <li><strong>Thu nhỏ vết thương:</strong> Hỗ trợ kéo mép và đẩy nhanh quá trình liền da.</li>
    <li><strong>Ít phải thay băng hơn:</strong> Thường chỉ thay mỗi <strong>48 – 72 giờ</strong>.</li>
    <li><strong>Tối ưu điều trị:</strong> Rút ngắn thời gian nằm viện và hỗ trợ phục hồi tốt hơn.</li>
  </ul>

  <hr>

  <!-- PHẦN 3: ĐỐI TƯỢNG & CHỐNG CHỈ ĐỊNH -->
  <h2 id="chi-dinh">3. Đối tượng phù hợp &amp; Chống chỉ định</h2>
  <div class="npwt-two-col">
    <div class="npwt-card npwt-card-yes">
      <h3>✅ Đối tượng phù hợp</h3>
      <ul>
        <li><strong>Vết loét mạn tính:</strong> Loét tỳ đè, loét bàn chân tiểu đường, loét do suy tĩnh mạch.</li>
        <li><strong>Vết thương cấp tính:</strong> Vết thương phẫu thuật, chấn thương, bỏng.</li>
        <li>Vết thương nhiễm trùng đã được kiểm soát.</li>
        <li>Vết thương hở lớn cần hỗ trợ liền da nhanh hơn.</li>
      </ul>
    </div>
    <div class="npwt-card npwt-card-no">
      <h3>⛔ Khi nào không nên áp dụng?</h3>
      <ul>
        <li>Vết thương có mô hoại tử khô hoặc hoại tử nặng.</li>
        <li>Nhiễm trùng chưa kiểm soát hoặc có nguy cơ lan rộng.</li>
        <li>Vết thương gần mạch máu lớn hoặc cơ quan nội tạng, có nguy cơ chảy máu nhiều.</li>
        <li>Người bệnh quá yếu, suy kiệt hoặc có chống chỉ định từ bác sĩ.</li>
      </ul>
    </div>
  </div>

  <hr>

  <!-- PHẦN 4: QUY TRÌNH THỰC HIỆN -->
  <h2 id="quy-trinh">4. Quy trình thực hiện liệu pháp hút áp lực âm</h2>
  <ul class="npwt-steps">
    <li>
      <span class="step-badge">1</span>
      <div><strong>Làm sạch vết thương:</strong> Bác sĩ hoặc điều dưỡng rửa sạch vết thương bằng dung dịch sát khuẩn để chuẩn bị tốt nền vết thương.</div>
    </li>
    <li>
      <span class="step-badge">2</span>
      <div><strong>Đặt băng gạc chuyên dụng:</strong> Cắt miếng xốp vừa với kích thước, hình dạng vết thương và phủ đều lên bề mặt tổn thương.</div>
    </li>
    <li>
      <span class="step-badge">3</span>
      <div><strong>Bọc kín vết thương:</strong> Dán màng bao phim phủ lên miếng xốp sao cho bờ miếng dán cách mép vết thương khoảng <strong>3 – 5 cm</strong> để đảm bảo kín khí khi hút chân không.</div>
    </li>
    <li>
      <span class="step-badge">4</span>
      <div><strong>Gắn hệ thống hút áp lực âm:</strong> Đục lỗ trên màng bao phim, gắn đầu hút và dán cố định lại. Nối ống dẫn vào bình chứa dịch trên máy, bật máy hút kiểm tra lực hút.</div>
    </li>
    <li>
      <span class="step-badge">5</span>
      <div><strong>Theo dõi và thay băng:</strong> Thay băng theo chỉ định của bác sĩ, thường từ <strong>2 – 3 ngày/lần</strong>.</div>
    </li>
  </ul>

  <div class="video-grid" style="max-width: 640px; margin-left: auto; margin-right: auto;">
    <div>
      <div class="video-wrapper">
        <iframe src="https://www.youtube.com/embed/MnOBIX7KHec" title="Quy trình của liệu pháp hút áp lực âm" allowfullscreen></iframe>
      </div>
      <p class="video-caption">Video hướng dẫn quy trình thực hiện (<a href="https://www.youtube.com/watch?v=MnOBIX7KHec" target="_blank" rel="noopener">Mở trên YouTube</a>)</p>
    </div>
  </div>

  <hr>

  <!-- PHẦN 5: CHĂM SÓC HỆ THỐNG -->
  <h2 id="cham-soc">5. Phương pháp chăm sóc hệ thống hút áp lực âm</h2>
  <ul>
    <li><strong>Kiểm tra hàng ngày:</strong> Đảm bảo máy hoạt động đúng cách, không rò rỉ hoặc tắc nghẽn.</li>
    <li><strong>Đảm bảo băng dán luôn kín:</strong> Tránh không khí lọt vào làm giảm hiệu quả hút.</li>
    <li><strong>Theo dõi dịch hút ra:</strong> Báo ngay cho nhân viên y tế nếu màu sắc, mùi hoặc lượng dịch thay đổi đột ngột.</li>
    <li><strong>Vệ sinh máy đúng cách:</strong> Lau bề mặt ngoài của máy bằng khăn mềm và dung dịch sát khuẩn; tránh để nước thấm vào trong máy.</li>
    <li><strong>Kiểm tra ống hút thường xuyên:</strong> Tránh gập ống, tắc nghẽn và tích tụ dịch.</li>
    <li><strong>Tránh làm ướt khi tắm:</strong> Nên dùng túi bảo vệ hoặc làm theo hướng dẫn của nhân viên y tế.</li>
  </ul>

  <div class="npwt-two-col">
    <figure class="npwt-figure npwt-fig-ok" style="margin: 0;">
      <img src="{{ '/assets/img/datmaydung.png' | relative_url }}" alt="Cách đặt máy hút áp lực âm đúng" class="zoomable-img">
      <figcaption>✅ Cách đặt máy đúng <span class="zoom-hint">(Chạm để phóng to)</span></figcaption>
    </figure>
    <figure class="npwt-figure npwt-fig-err" style="margin: 0;">
      <img src="{{ '/assets/img/datmaysai.png' | relative_url }}" alt="Cách đặt máy hút áp lực âm sai" class="zoomable-img">
      <figcaption>❌ Cách đặt máy sai <span class="zoom-hint">(Chạm để phóng to)</span></figcaption>
    </figure>
  </div>

  <hr>

  <!-- PHẦN 6: HỆ THỐNG CẢNH BÁO -->
  <h2 id="canh-bao">6. Nhận biết hệ thống cảnh báo trên máy</h2>
  <p>Hệ thống cảnh báo giúp đảm bảo an toàn và hiệu quả suốt quá trình điều trị:</p>

  <figure class="npwt-figure" style="max-width: 560px;">
    <img src="{{ '/assets/img/manhinh.png' | relative_url }}" alt="Màn hình của máy hút áp lực âm" class="zoomable-img">
    <figcaption>Màn hình hiển thị của máy hút áp lực âm <span class="zoom-hint">(Chạm để phóng to)</span></figcaption>
  </figure>

  <h3>Cảnh báo đầy bình chứa dịch</h3>
  <p>Khi bình chứa dịch đã đầy, cần thay thế hoặc xử lý dịch theo hướng dẫn của nhân viên y tế.</p>
  <figure class="npwt-figure" style="max-width: 300px; margin-left: 0;">
    <img src="{{ '/assets/img/tuiday.png' | relative_url }}" alt="Cảnh báo đầy bình chứa dịch" class="zoomable-img">
    <figcaption>Đầy bình chứa dịch</figcaption>
  </figure>

  <h3>Cảnh báo lỗi hệ thống (chưa đóng / bị khóa / bị rò rỉ)</h3>
  <div class="npwt-grid-3">
    <figure class="npwt-figure" style="margin: 0;">
      <img src="{{ '/assets/img/chuadong.png' | relative_url }}" alt="Cảnh báo hệ thống chưa đóng" class="zoomable-img">
      <figcaption>Chưa đóng</figcaption>
    </figure>
    <figure class="npwt-figure" style="margin: 0;">
      <img src="{{ '/assets/img/bikhoa.png' | relative_url }}" alt="Cảnh báo hệ thống bị khóa" class="zoomable-img">
      <figcaption>Bị khóa</figcaption>
    </figure>
    <figure class="npwt-figure" style="margin: 0;">
      <img src="{{ '/assets/img/rori.png' | relative_url }}" alt="Cảnh báo hệ thống bị rò rỉ" class="zoomable-img">
      <figcaption>Bị rò rỉ</figcaption>
    </figure>
  </div>

  <h3>Cảnh báo lỗi nguồn điện</h3>
  <p>Kiểm tra nguồn cắm điện hoặc pin của máy để đảm bảo máy luôn hoạt động ổn định.</p>
  <div class="npwt-two-col" style="max-width: 560px;">
    <figure class="npwt-figure" style="margin: 0;">
      <img src="{{ '/assets/img/pinyeu.png' | relative_url }}" alt="Cảnh báo pin yếu" class="zoomable-img">
      <figcaption>Pin yếu</figcaption>
    </figure>
    <figure class="npwt-figure" style="margin: 0;">
      <img src="{{ '/assets/img/hetpin.png' | relative_url }}" alt="Cảnh báo hết pin" class="zoomable-img">
      <figcaption>Hết pin</figcaption>
    </figure>
  </div>

  <h3>Cảnh báo khác</h3>
  <p>Nếu máy phát tín hiệu cảnh báo mà bạn không xác định được nguyên nhân, hãy liên hệ nhân viên y tế để được hỗ trợ.</p>
  <div class="npwt-two-col" style="max-width: 560px;">
    <figure class="npwt-figure" style="margin: 0;">
      <img src="{{ '/assets/img/treomay.png' | relative_url }}" alt="Cảnh báo treo máy" class="zoomable-img">
      <figcaption>Treo máy</figcaption>
    </figure>
    <figure class="npwt-figure" style="margin: 0;">
      <img src="{{ '/assets/img/loitrongmay.png' | relative_url }}" alt="Cảnh báo lỗi bên trong máy" class="zoomable-img">
      <figcaption>Lỗi bên trong máy</figcaption>
    </figure>
  </div>

  <hr>

  <!-- PHẦN 7: LƯU Ý QUAN TRỌNG -->
  <h2 id="luu-y">7. Những lưu ý quan trọng khi sử dụng</h2>
  <div class="npwt-alert-warning">
    <ul style="margin: 0; padding-left: 20px;">
      <li>Tuân thủ hướng dẫn của nhân viên y tế về tần suất thay băng và cách chăm sóc vết thương.</li>
      <li>Theo dõi các dấu hiệu bất thường như <strong>đau nhiều, chảy máu, sưng đỏ, có mùi hôi từ vết thương</strong> và báo ngay cho nhân viên y tế.</li>
      <li><strong>Không tự ý tháo băng hoặc tắt máy hút</strong> nếu chưa có chỉ định.</li>
      <li>Duy trì chế độ ăn uống lành mạnh, tập luyện nhẹ nhàng và giữ tinh thần lạc quan để quá trình hồi phục diễn ra tốt nhất.</li>
    </ul>
  </div>

</div>

<script>
  (function () {
    const contentEl = document.getElementById('article-body');

    // 1. Điều chỉnh cỡ chữ (A- / A+) & Nút In
    let currentSize = window.innerWidth <= 600 ? 15.5 : 16;
    const decBtn = document.getElementById('font-dec');
    const incBtn = document.getElementById('font-inc');
    const printBtn = document.getElementById('print-btn');

    if (decBtn && incBtn && contentEl) {
      decBtn.addEventListener('click', () => {
        if (currentSize > 13) {
          currentSize -= 1;
          contentEl.style.fontSize = currentSize + 'px';
        }
      });
      incBtn.addEventListener('click', () => {
        if (currentSize < 22) {
          currentSize += 1;
          contentEl.style.fontSize = currentSize + 'px';
        }
      });
    }
    if (printBtn) {
      printBtn.addEventListener('click', () => window.print());
    }

    // 2. Phóng to ảnh khi chạm/bấm vào (Lightbox)
    const lightbox = document.getElementById('img-lightbox');
    const lightboxImg = document.getElementById('lightbox-img');
    const lightboxClose = document.getElementById('lightbox-close');

    document.querySelectorAll('.zoomable-img').forEach((img) => {
      img.addEventListener('click', () => {
        lightboxImg.src = img.src;
        lightboxImg.alt = img.alt;
        lightbox.style.display = 'flex';
      });
    });

    function closeLightbox() {
      lightbox.style.display = 'none';
      lightboxImg.src = '';
    }
    if (lightboxClose) lightboxClose.addEventListener('click', closeLightbox);
    if (lightbox) {
      lightbox.addEventListener('click', (e) => {
        if (e.target === lightbox) closeLightbox();
      });
    }
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && lightbox.style.display === 'flex') closeLightbox();
    });

    // 3. Thanh tiến trình đọc & Nút lên đầu trang
    const progressBar = document.getElementById('read-progress-bar');
    const backToTop = document.getElementById('back-to-top');
    window.addEventListener('scroll', () => {
      const scrollTop = window.scrollY || document.documentElement.scrollTop;
      const docHeight = document.documentElement.scrollHeight - window.innerHeight;
      if (progressBar && docHeight > 0) {
        progressBar.style.width = Math.min(100, (scrollTop / docHeight) * 100) + '%';
      }
      if (backToTop) {
        backToTop.style.display = scrollTop > 300 ? 'block' : 'none';
      }
    }, { passive: true });

    if (backToTop) {
      backToTop.addEventListener('click', () => {
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });
    }

    // 4. Tự động tính thời gian đọc (tốc độ trung bình 200 từ/phút)
    const timeEl = document.getElementById('reading-time');
    if (contentEl && timeEl) {
      const text = contentEl.innerText || contentEl.textContent || '';
      const words = text.trim().split(/\s+/).filter(Boolean).length;
      const minutes = Math.max(1, Math.ceil(words / 200));
      timeEl.textContent = `~${minutes} phút`;
    }

    // 5. Đếm Lượt xem & Lượt đọc thực sự trên GitHub Pages
    const hostKey = window.location.hostname.replace(/[^a-z0-9]+/gi, '-').toLowerCase() || 'github-npwt';
    const pageKey = (window.location.pathname || 'home')
      .toLowerCase()
      .replace(/[^a-z0-9]+/g, '-')
      .replace(/^-|-$/g, '') || 'home';

    const viewEl = document.getElementById('page-view-count');
    const readEl = document.getElementById('page-read-count');

    function updateCounter(key, isIncrement, element) {
      if (!element) return;
      const url = isIncrement
        ? `https://api.counterapi.dev/v1/${hostKey}/${key}/up`
        : `https://api.counterapi.dev/v1/${hostKey}/${key}`;

      fetch(url)
        .then((res) => res.json())
        .then((data) => {
          element.textContent = (typeof data.count === 'number')
            ? data.count.toLocaleString('vi-VN')
            : '1';
        })
        .catch(() => {
          element.textContent = '—';
        });
    }

    const viewFlag = 'viewed_' + pageKey;
    const hasViewed = sessionStorage.getItem(viewFlag);
    updateCounter(pageKey, !hasViewed, viewEl);
    if (!hasViewed) sessionStorage.setItem(viewFlag, '1');

    const readKey = pageKey + '-reads';
    const readFlag = 'read_' + pageKey;
    const hasRead = sessionStorage.getItem(readFlag);
    updateCounter(readKey, false, readEl);

    if (!hasRead && readEl) {
      let timePassed = false;
      let scrolledEnough = false;
      let readRecorded = false;

      function tryRecordRead() {
        if (timePassed && scrolledEnough && !readRecorded) {
          readRecorded = true;
          sessionStorage.setItem(readFlag, '1');
          updateCounter(readKey, true, readEl);
        }
      }

      setTimeout(() => {
        timePassed = true;
        tryRecordRead();
      }, 10000);

      window.addEventListener('scroll', () => {
        if (scrolledEnough) return;
        const scrollTop = window.scrollY || document.documentElement.scrollTop;
        const docHeight = document.documentElement.scrollHeight - window.innerHeight;
        if (docHeight <= 0 || (scrollTop / docHeight) >= 0.8) {
          scrolledEnough = true;
          tryRecordRead();
        }
      }, { passive: true });
    }
  })();
</script>
