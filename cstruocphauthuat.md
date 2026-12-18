---
layout: page
title: "Chăm sóc trước phẫu thuật"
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
  .preop-content {
    line-height: 1.7;
    color: #24292e;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    font-size: 16px;
    overflow-x: hidden;
  }
  .preop-content h2,
  .preop-content h3 {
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

  /* Hộp giới thiệu */
  .preop-lead {
    font-size: 1.03rem;
    padding: 14px 16px;
    background-color: #f0f7ff;
    border-left: 4px solid #0969da;
    border-radius: 6px;
    margin-bottom: 18px;
  }

  /* Mục lục nhanh (cuộn ngang trên điện thoại) */
  .preop-toc {
    background: #f6f8fa;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    padding: 12px 14px;
    margin-bottom: 22px;
  }
  .preop-toc strong {
    display: block;
    margin-bottom: 8px;
    color: #24292e;
    font-size: 0.93rem;
  }
  .preop-toc-links {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
  .preop-toc-links a {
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
  .preop-toc-links a:active,
  .preop-toc-links a:hover {
    background: #0969da;
    color: #ffffff;
    border-color: #0969da;
  }

  /* Lưới thẻ */
  .preop-card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 14px;
    margin: 16px 0;
  }
  .preop-card {
    padding: 15px 16px;
    border: 1px solid #d0d7de;
    border-top: 3px solid #0969da;
    border-radius: 8px;
    background: #ffffff;
  }
  .preop-card h3 {
    margin-top: 0;
    margin-bottom: 8px;
    font-size: 1.05rem;
    color: #0969da;
  }
  .preop-card p {
    margin-bottom: 0;
  }

  /* Checklist chăm sóc da */
  .preop-checklist {
    list-style: none;
    padding-left: 0;
    margin: 14px 0;
  }
  .preop-checklist li {
    position: relative;
    padding: 10px 14px 10px 38px;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    background: #ffffff;
    margin-bottom: 10px;
  }
  .preop-checklist li::before {
    content: "✔";
    position: absolute;
    left: 14px;
    top: 10px;
    color: #1a7f37;
    font-weight: bold;
  }

  /* Hộp cảnh báo & Quy tắc nhịn ăn */
  .preop-alert-warning {
    padding: 14px 16px;
    border-radius: 8px;
    margin: 16px 0;
    background-color: #fff8c5;
    border-left: 4px solid #d4a72c;
  }
  .preop-alert-danger {
    padding: 16px 18px;
    border-radius: 8px;
    margin: 18px 0;
    background-color: #ffebe9;
    border-left: 4px solid #cf222e;
  }
  .fasting-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 12px;
    margin-top: 12px;
  }
  .fasting-box {
    text-align: center;
    padding: 14px 12px;
    background: #ffffff;
    border: 1px solid #ff8182;
    border-radius: 8px;
  }
  .fasting-time {
    font-size: 1.65rem;
    font-weight: 700;
    color: #cf222e;
    display: block;
    line-height: 1.2;
    margin-bottom: 4px;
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
    .preop-content { font-size: 15.5px; line-height: 1.65; }
    .med-meta-bar { flex-direction: column; align-items: flex-start; padding: 10px 12px; }
    .reader-tools { width: 100%; border-top: 1px solid #d0d7de; padding-top: 8px; }
    .preop-toc-links { flex-wrap: nowrap; overflow-x: auto; -webkit-overflow-scrolling: touch; padding-bottom: 4px; }
    .preop-toc-links::-webkit-scrollbar { display: none; }
    .preop-card-grid, .fasting-grid { grid-template-columns: 1fr; }
    .preop-content h2 { font-size: 1.25rem; }
  }

  @media print {
    #read-progress-bar, #back-to-top, .reader-tools, .preop-toc {
      display: none !important;
    }
  }
</style>

<div id="read-progress-bar"></div>
<button id="back-to-top" title="Lên đầu trang" aria-label="Lên đầu trang">↑</button>

<div class="preop-content" id="article-body">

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

  <!-- Mục lục điều hướng nhanh -->
  <nav class="preop-toc" aria-label="Mục lục nhanh">
    <strong>📌 Đi nhanh đến nội dung (vuốt ngang →):</strong>
    <div class="preop-toc-links">
      <a href="#tham-kham">1. Thăm khám</a>
      <a href="#phap-ly">2. Thủ tục pháp lý</a>
      <a href="#cham-soc-da">3. Chăm sóc da</a>
      <a href="#dinh-duong">4. Dinh dưỡng &amp; Nhịn ăn</a>
    </div>
  </nav>

  <!-- 1. Thăm khám trước phẫu thuật -->
  <h2 id="tham-kham">1. Thăm khám trước phẫu thuật</h2>
  <div class="preop-lead">
    Đây là bước quan trọng giúp <strong>giảm thiểu nguy cơ biến chứng</strong> trong và sau phẫu thuật, đảm bảo cuộc mổ diễn ra an toàn và thuận lợi nhất cho người bệnh.
  </div>

  <div class="preop-card-grid">
    <div class="preop-card">
      <h3>🩺 Khám tiền mê</h3>
      <p>Bác sĩ gây mê đánh giá toàn diện chức năng các cơ quan và khả năng chịu đựng cuộc phẫu thuật; đồng thời kết hợp điều trị các bệnh lý phối hợp (tim mạch, huyết áp, đái tháo đường, hô hấp, dinh dưỡng…), bổ sung xét nghiệm, dự trù máu, quyết định phương pháp gây mê và giảm đau sau mổ.</p>
    </div>
    <div class="preop-card">
      <h3>📋 Thông tin cần cung cấp</h3>
      <p>Người bệnh cần cung cấp đầy đủ thông tin về bệnh kèm theo như tiền sử dị ứng, hen suyễn, tăng huyết áp, đái tháo đường, tiền sử phẫu thuật trước đây và các thuốc đang sử dụng.</p>
    </div>
    <div class="preop-card">
      <h3>💬 Giải thích &amp; Tư vấn</h3>
      <p>Nhân viên y tế (bác sĩ, điều dưỡng...) giải thích về phương pháp gây tê, gây mê, giảm đau sẽ áp dụng, các điểm cần phối hợp của người bệnh cũng như các nguy cơ có thể xảy ra.</p>
    </div>
  </div>

  <hr>

  <!-- 2. Thủ tục pháp lý -->
  <h2 id="phap-ly">2. Thủ tục pháp lý trước phẫu thuật</h2>
  <p>Sau khi được cung cấp đầy đủ thông tin về phẫu thuật, người bệnh sẽ <strong>ký cam kết chấp thuận</strong> cho bác sĩ thực hiện phẫu thuật điều trị theo kế hoạch.</p>
  <div class="preop-alert-warning">
    <strong>⚠️ Lưu ý:</strong> Tùy vào tính chất phẫu thuật, người bệnh có thể được yêu cầu ký cam kết và hoàn tất thủ tục cần thiết bao gồm cả nghĩa vụ tài chính. Người <strong>dưới 18 tuổi</strong> phải có <strong>cha mẹ hoặc người giám hộ</strong> ký vào các cam kết chấp thuận nói trên.
  </div>

  <hr>

  <!-- 3. Chăm sóc da và dặn dò -->
  <h2 id="cham-soc-da">3. Chăm sóc da và dặn dò trước phẫu thuật</h2>
  <ul class="preop-checklist">
    <li><strong>Giữ da sạch sẽ:</strong> Nên tắm rửa toàn thân trong vòng 24 giờ trước phẫu thuật (tốt nhất vào buổi sáng ngày phẫu thuật). Sử dụng xà phòng chứa <em>chlorhexidine gluconate (CHG) 2–4%</em> hoặc dung dịch sát khuẩn tương đương để làm sạch vùng da cần phẫu thuật; đảm bảo không để lại cặn xà phòng trên da.</li>
    <li><strong>Không tự ý cạo lông vùng phẫu thuật:</strong> Nếu cần, nhân viên y tế sẽ thực hiện bằng phương pháp an toàn.</li>
    <li><strong>Tránh dùng sản phẩm gây kích ứng:</strong> Không sử dụng kem dưỡng, dầu hoặc nước hoa trên vùng da sẽ phẫu thuật.</li>
    <li><strong>Thay quần áo sạch sẽ</strong> theo hướng dẫn của bệnh viện.</li>
    <li><strong>Tháo bỏ vật dụng cá nhân:</strong> Trước khi phẫu thuật, cần tháo răng giả (nếu có) và các tư trang cá nhân.</li>
    <li><strong>Kiểm tra vòng đeo tay thông tin</strong> của người bệnh để đảm bảo chính xác.</li>
  </ul>

  <hr>

  <!-- 4. Chế độ dinh dưỡng -->
  <h2 id="dinh-duong">4. Chế độ dinh dưỡng trước phẫu thuật</h2>
  <ul>
    <li>Uống đủ nước, ăn thực phẩm giàu vitamin để giúp da khỏe mạnh và hỗ trợ quá trình phục hồi.</li>
    <li><strong>Ngày trước phẫu thuật:</strong> Cho ăn thức ăn nhẹ, mềm, ít chất xơ.</li>
  </ul>

  <div class="preop-alert-danger">
    <strong>⛔ Quy tắc nhịn ăn uống trong ngày phẫu thuật:</strong>
    <div class="fasting-grid">
      <div class="fasting-box">
        <span class="fasting-time">6 giờ</span>
        <span>Nhịn ăn hoàn toàn trước phẫu thuật</span>
      </div>
      <div class="fasting-box">
        <span class="fasting-time">2 giờ</span>
        <span>Không uống các chất lỏng trong suốt trước phẫu thuật</span>
      </div>
    </div>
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

    // 2. Thanh tiến trình đọc & Nút cuộn lên đầu trang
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

    // 3. Tự động tính thời gian đọc (tốc độ trung bình 200 từ/phút)
    const timeEl = document.getElementById('reading-time');
    if (contentEl && timeEl) {
      const text = contentEl.innerText || contentEl.textContent || '';
      const words = text.trim().split(/\s+/).filter(Boolean).length;
      const minutes = Math.max(1, Math.ceil(words / 200));
      timeEl.textContent = `~${minutes} phút`;
    }

    // 4. Đếm Lượt xem & Lượt đọc thực sự trên GitHub Pages
    const hostKey = window.location.hostname.replace(/[^a-z0-9]+/gi, '-').toLowerCase() || 'github-preop';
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

    // Lượt xem (View)
    const viewFlag = 'viewed_' + pageKey;
    const hasViewed = sessionStorage.getItem(viewFlag);
    updateCounter(pageKey, !hasViewed, viewEl);
    if (!hasViewed) sessionStorage.setItem(viewFlag, '1');

    // Lượt đọc thực sự (Read): ở lại >= 10s VÀ cuộn >= 80% bài viết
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
