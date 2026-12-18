---
layout: page
title: "Chăm sóc & Cảnh báo máy hút áp lực âm"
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

  /* Checklist chăm sóc */
  .npwt-checklist {
    list-style: none;
    padding-left: 0;
    margin: 14px 0 20px;
  }
  .npwt-checklist li {
    position: relative;
    padding: 10px 14px 10px 38px;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    background: #ffffff;
    margin-bottom: 10px;
  }
  .npwt-checklist li::before {
    content: "✔";
    position: absolute;
    left: 14px;
    top: 10px;
    color: #1a7f37;
    font-weight: bold;
  }

  /* Lưới 2 cột & 3 cột */
  .npwt-two-col {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 16px;
    margin: 16px 0;
  }
  .npwt-grid-3 {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 14px;
    margin: 14px 0 22px;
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

  /* Hộp lưu ý quan trọng */
  .npwt-alert-warning {
    padding: 16px 18px;
    border-radius: 8px;
    margin: 18px 0;
    background-color: #fff8c5;
    border-left: 4px solid #d4a72c;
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
    .npwt-two-col { grid-template-columns: 1fr; }
    .npwt-grid-3 { grid-template-columns: repeat(2, 1fr); gap: 10px; }
    .npwt-content h2 { font-size: 1.25rem; }
    .npwt-content h3 { font-size: 1.06rem; }
  }

  @media print {
    #read-progress-bar, #back-to-top, .reader-tools, .npwt-toc, .zoom-hint {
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

  <!-- Mục lục điều hướng nhanh -->
  <nav class="npwt-toc" aria-label="Mục lục nhanh">
    <strong>📌 Đi nhanh đến nội dung (vuốt ngang →):</strong>
    <div class="npwt-toc-links">
      <a href="#cham-soc">1. Chăm sóc hệ thống</a>
      <a href="#dat-may">Cách đặt máy đúng/sai</a>
      <a href="#canh-bao">2. Hệ thống cảnh báo</a>
      <a href="#luu-y">3. Lưu ý quan trọng</a>
    </div>
  </nav>

  <!-- 1. Phương pháp chăm sóc -->
  <h2 id="cham-soc">1. Phương pháp chăm sóc hệ thống hút áp lực âm</h2>
  <ul class="npwt-checklist">
    <li><strong>Kiểm tra hàng ngày:</strong> Đảm bảo máy hoạt động đúng cách, không bị rò rỉ hoặc tắc nghẽn.</li>
    <li><strong>Đảm bảo băng dán luôn kín:</strong> Duy trì áp lực hút hiệu quả, tránh không khí lọt vào làm ảnh hưởng quá trình điều trị.</li>
    <li><strong>Theo dõi lượng dịch hút ra:</strong> Nếu có sự thay đổi đột ngột về màu sắc, mùi hoặc lượng dịch, cần báo ngay cho nhân viên y tế.</li>
    <li><strong>Vệ sinh máy hút đúng hướng dẫn:</strong> Lau sạch bề mặt ngoài của máy bằng khăn mềm và dung dịch sát khuẩn, tránh để nước thấm vào máy.</li>
    <li><strong>Kiểm tra ống hút thường xuyên:</strong> Tránh tắc nghẽn, gập ống và tích tụ dịch.</li>
    <li><strong>Tránh làm ướt khi tắm:</strong> Nên sử dụng túi bảo vệ hoặc làm theo hướng dẫn của nhân viên y tế.</li>
  </ul>

  <h3 id="dat-may">Cách đặt máy hút áp lực âm</h3>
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

  <!-- 2. Hệ thống cảnh báo -->
  <h2 id="canh-bao">2. Nhận biết hệ thống cảnh báo của máy</h2>
  <p>Hệ thống cảnh báo là một phần quan trọng giúp đảm bảo an toàn và hiệu quả trong quá trình điều trị:</p>

  <figure class="npwt-figure" style="max-width: 560px;">
    <img src="{{ '/assets/img/manhinh.png' | relative_url }}" alt="Màn hình của máy hút áp lực âm" class="zoomable-img">
    <figcaption>Màn hình hiển thị của máy hút áp lực âm <span class="zoom-hint">(Chạm để phóng to)</span></figcaption>
  </figure>

  <h3>Cảnh báo đầy bình chứa dịch</h3>
  <p>Khi bình chứa dịch đã đầy, cần thay thế hoặc đổ dịch theo hướng dẫn của nhân viên y tế.</p>
  <figure class="npwt-figure" style="max-width: 300px; margin-left: 0;">
    <img src="{{ '/assets/img/tuiday.png' | relative_url }}" alt="Cảnh báo đầy bình chứa dịch" class="zoomable-img">
    <figcaption>Cảnh báo đầy bình chứa dịch</figcaption>
  </figure>

  <h3>Cảnh báo lỗi hệ thống chưa đóng / bị khóa / bị rò rỉ</h3>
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
  <p>Nếu máy phát ra tín hiệu cảnh báo mà bạn không xác định được nguyên nhân, hãy liên hệ nhân viên y tế để được hỗ trợ.</p>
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

  <!-- 3. Những lưu ý quan trọng -->
  <h2 id="luu-y">3. Những lưu ý quan trọng khi sử dụng</h2>
  <div class="npwt-alert-warning">
    <ul style="margin: 0; padding-left: 20px;">
      <li>Cần tuân thủ hướng dẫn của nhân viên y tế về tần suất thay băng và cách chăm sóc vết thương.</li>
      <li>Theo dõi các dấu hiệu bất thường như <strong>đau nhiều, chảy máu, sưng đỏ, có mùi hôi từ vết thương</strong> và báo ngay cho nhân viên y tế.</li>
      <li><strong>Không tự ý tháo băng hoặc tắt máy hút</strong> nếu chưa có chỉ định.</li>
      <li>Duy trì chế độ ăn uống lành mạnh, tập luyện nhẹ nhàng và có tinh thần lạc quan để quá trình hồi phục diễn ra tốt nhất.</li>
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

    // 3. Thanh tiến trình đọc & Nút cuộn lên đầu trang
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
