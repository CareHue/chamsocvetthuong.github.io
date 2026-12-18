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
  .reader-tools button:active {
    background: #eaeef2;
  }
  /* Hộp giới thiệu nổi bật */
  .npwt-lead {
    font-size: 1.03rem;
    padding: 14px 16px;
    background-color: #f0f7ff;
    border-left: 4px solid #0969da;
    border-radius: 6px;
    margin-bottom: 20px;
  }
  /* Mục lục nhanh (cuộn ngang mượt trên điện thoại) */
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
    font-size: 0.86rem;
    white-space: nowrap;
    -webkit-tap-highlight-color: transparent;
  }
  .npwt-toc-links a:active,
  .npwt-toc-links a:hover {
    background: #0969da;
    color: #ffffff;
    border-color: #0969da;
  }
  /* Lưới thẻ lợi ích */
  .npwt-card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 12px;
    margin: 16px 0 22px;
  }
  .npwt-card {
    padding: 14px 16px;
    border: 1px solid #d0d7de;
    border-top: 3px solid #0969da;
    border-radius: 8px;
    background: #ffffff;
  }
  .npwt-card strong {
    display: block;
    color: #0969da;
    margin-bottom: 4px;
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
  /* Hộp tác dụng sinh học */
  .npwt-effect-box {
    padding: 14px 16px;
    background: #dafbe1;
    border-left: 4px solid #1a7f37;
    border-radius: 6px;
    margin: 16px 0;
  }
  .npwt-effect-box ul {
    padding-left: 20px;
    margin-bottom: 0;
  }
  /* Hình ảnh có tính năng phóng to (Lightbox) */
  .npwt-figure {
    text-align: center;
    margin: 20px auto;
    padding: 10px;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    background: #fafbfc;
    max-width: 720px;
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
    font-style: italic;
  }
  .zoom-hint {
    font-size: 0.8rem;
    color: #0969da;
    display: block;
    margin-top: 4px;
  }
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
  /* Modal phóng to ảnh */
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
  /* Nút cuộn lên đầu trang (vừa ngón tay) */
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
  #back-to-top:active { background: #0550ae; }

  /* Tối ưu riêng cho màn hình điện thoại (<= 600px) */
  @media (max-width: 600px) {
    .npwt-content {
      font-size: 15.5px;
      line-height: 1.65;
    }
    .med-meta-bar {
      flex-direction: column;
      align-items: flex-start;
      padding: 10px 12px;
    }
    .reader-tools {
      width: 100%;
      justify-content: flex-start;
      border-top: 1px solid #d0d7de;
      padding-top: 8px;
    }
    .npwt-toc-links {
      flex-wrap: nowrap;
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
      padding-bottom: 4px;
    }
    .npwt-toc-links::-webkit-scrollbar {
      display: none;
    }
    .npwt-card-grid,
    .video-grid {
      grid-template-columns: 1fr;
    }
    .npwt-figure {
      padding: 8px;
      margin: 16px 0;
    }
    .npwt-steps li {
      padding: 11px 12px;
    }
    .npwt-content h2 {
      font-size: 1.28rem;
    }
    .npwt-content h3 {
      font-size: 1.08rem;
    }
  }

  /* Tối ưu khi bấm In / Lưu PDF */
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

  <!-- Thanh thông tin: Lượt xem, Lượt đọc, Thời gian đọc, Cỡ chữ & In -->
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
  <div class="npwt-lead" id="tong-quan">
    <strong>Liệu pháp hút áp lực âm (NPWT)</strong> là phương pháp điều trị vết thương tiên tiến, sử dụng áp suất âm để tạo môi trường thuận lợi cho quá trình hồi phục mô.
  </div>

  <!-- Mục lục điều hướng nhanh (vuốt ngang trên điện thoại) -->
  <nav class="npwt-toc" aria-label="Mục lục nhanh">
    <strong>📌 Đi nhanh đến nội dung (vuốt ngang →):</strong>
    <div class="npwt-toc-links">
      <a href="#loi-ich">1. Lợi ích</a>
      <a href="#video-may">Video máy hút</a>
      <a href="#quy-trinh">2. Quy trình</a>
      <a href="#co-che">3. Cơ chế</a>
      <a href="#video-co-che">Video cơ chế</a>
    </div>
  </nav>

  <!-- 1. Lợi ích -->
  <h2 id="loi-ich">1. Lợi ích nổi bật của phương pháp</h2>
  <p>Phương pháp này hỗ trợ quá trình phục hồi tối ưu thông qua nhiều tác động tích cực:</p>
  <div class="npwt-card-grid">
    <div class="npwt-card">
      <strong>💧 Làm sạch hiệu quả</strong>
      Loại bỏ dịch viêm, dịch tiết và vi khuẩn tại ổ tổn thương.
    </div>
    <div class="npwt-card">
      <strong>🩸 Tăng cường tuần hoàn</strong>
      Cải thiện lưu lượng máu nuôi dưỡng và kích thích tái tạo mô mới.
    </div>
    <div class="npwt-card">
      <strong>🛡️ Giảm nguy cơ nhiễm trùng</strong>
      Hệ thống kín giúp hạn chế tối đa sự xâm nhập của vi khuẩn.
    </div>
    <div class="npwt-card">
      <strong>⏱️ Rút ngắn thời gian lành</strong>
      Nâng cao hiệu quả điều trị và tối ưu quá trình hồi phục.
    </div>
  </div>

  <figure class="npwt-figure">
    <img src="{{ '/assets/img/hethongmay.png' | relative_url }}" alt="Hệ thống máy hút áp lực âm" class="zoomable-img">
    <figcaption>Hình 1: Cấu tạo hệ thống máy hút áp lực âm trong điều trị vết thương. <span class="zoom-hint">(Chạm vào ảnh để phóng to)</span></figcaption>
  </figure>

  <h3 id="video-may">Video minh họa: Hệ thống máy hút áp lực âm</h3>
  <div class="video-grid">
    <div>
      <div class="video-wrapper">
        <iframe src="https://www.youtube.com/embed/2-9p-uYjFE4" title="Hệ thống máy hút áp lực âm - Phần 1" allowfullscreen></iframe>
      </div>
      <p class="video-caption">Video 1: Tổng quan hệ thống (<a href="https://www.youtube.com/watch?v=2-9p-uYjFE4" target="_blank" rel="noopener">Mở trên YouTube</a>)</p>
    </div>
    <div>
      <div class="video-wrapper">
        <iframe src="https://www.youtube.com/embed/ChYVGQU0oVw" title="Hệ thống máy hút áp lực âm - Phần 2" allowfullscreen></iframe>
      </div>
      <p class="video-caption">Video 2: Hướng dẫn thiết lập (<a href="https://www.youtube.com/watch?v=ChYVGQU0oVw" target="_blank" rel="noopener">Mở trên YouTube</a>)</p>
    </div>
  </div>

  <hr>

  <!-- 2. Quy trình thực hiện -->
  <h2 id="quy-trinh">2. Quy trình thực hiện cơ bản</h2>
  <ul class="npwt-steps">
    <li>
      <span class="step-badge">1</span>
      <div><strong>Đặt miếng xốp chuyên dụng:</strong> Miếng xốp được đặt vừa vặn trực tiếp lên bề mặt vết thương.</div>
    </li>
    <li>
      <span class="step-badge">2</span>
      <div><strong>Bọc kín bằng màng dán Opsite:</strong> Cố định kín khí quanh vùng vết thương để duy trì áp suất âm ổn định.</div>
    </li>
    <li>
      <span class="step-badge">3</span>
      <div><strong>Kết nối máy hút áp lực âm:</strong> Nối qua hệ thống dây dẫn kín; máy sẽ tạo áp lực âm để hút dịch tiết, loại bỏ vi khuẩn và giữ độ ẩm lý tưởng cho vùng điều trị.</div>
    </li>
  </ul>

  <!-- 3. Cơ chế & Tác dụng -->
  <h2 id="co-che">3. Cơ chế hoạt động và tác dụng chính</h2>
  <div class="npwt-effect-box">
    <p style="margin-top: 0;"><strong>✅ Các tác dụng sinh học chính của liệu pháp:</strong></p>
    <ul>
      <li>Cải thiện lưu lượng tưới máu cục bộ.</li>
      <li>Tăng sinh mô hạt và tăng tân tạo mạch máu.</li>
      <li>Loại bỏ dịch tiết ứ đọng và giảm phù nề.</li>
      <li>Giảm sự xâm nhập của vi khuẩn vào vết thương.</li>
    </ul>
  </div>

  <figure class="npwt-figure">
    <img src="{{ '/assets/img/coche.png' | relative_url }}" alt="Cơ chế hoạt động của liệu pháp hút áp lực âm" class="zoomable-img">
    <figcaption>Hình 2: Cơ chế hoạt động của liệu pháp hút áp lực âm lên bề mặt và mô vết thương. <span class="zoom-hint">(Chạm vào ảnh để phóng to)</span></figcaption>
  </figure>

  <h3 id="video-co-che">Video minh họa: Cơ chế hoạt động</h3>
  <div class="video-grid" style="max-width: 680px; margin-left: auto; margin-right: auto;">
    <div>
      <div class="video-wrapper">
        <iframe src="https://www.youtube.com/embed/mm77mbiQPqk" title="Cơ chế hoạt động của liệu pháp hút áp lực âm" allowfullscreen></iframe>
      </div>
      <p class="video-caption">Cơ chế hoạt động chi tiết (<a href="https://www.youtube.com/watch?v=mm77mbiQPqk" target="_blank" rel="noopener">Mở trên YouTube</a>)</p>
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
