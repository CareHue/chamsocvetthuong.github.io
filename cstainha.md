---
layout: page
title: "Chăm sóc vết thương tại nhà"
---

<style>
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
  .wound-content {
    line-height: 1.7;
    color: #24292e;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    font-size: 16px;
  }
  /* Thanh thông tin & Công cụ cỡ chữ */
  .med-meta-bar {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    padding: 10px 16px;
    background-color: #f6f8fa;
    border: 1px solid #d0d7de;
    border-radius: 6px;
    margin-bottom: 20px;
    font-size: 0.9rem;
    color: #57606a;
  }
  .med-meta-group {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 14px;
  }
  .med-meta-item {
    display: inline-flex;
    align-items: center;
    gap: 6px;
  }
  .med-badge {
    background: #ddf4ff;
    color: #0969da;
    font-weight: 600;
    padding: 2px 10px;
    border-radius: 999px;
  }
  .font-controls button {
    padding: 3px 9px;
    border: 1px solid #d0d7de;
    background: #ffffff;
    border-radius: 4px;
    cursor: pointer;
    font-weight: 600;
    color: #24292e;
  }
  .font-controls button:hover {
    background: #eaeef2;
  }
  .wound-lead {
    font-size: 1.05rem;
    padding: 15px 20px;
    background-color: #f0f7ff;
    border-left: 4px solid #0969da;
    border-radius: 4px;
    margin-bottom: 22px;
  }
  /* Mục lục nhanh */
  .wound-toc {
    background: #f6f8fa;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    padding: 12px 16px;
    margin-bottom: 24px;
  }
  .wound-toc strong {
    display: block;
    margin-bottom: 8px;
    color: #24292e;
    font-size: 0.95rem;
  }
  .wound-toc-links {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
  .wound-toc-links a {
    padding: 4px 12px;
    background: #ffffff;
    border: 1px solid #d0d7de;
    border-radius: 999px;
    color: #0969da;
    text-decoration: none;
    font-size: 0.86rem;
  }
  .wound-toc-links a:hover {
    background: #0969da;
    color: #ffffff;
    border-color: #0969da;
  }
  /* Thẻ từng bước quy trình */
  .step-card {
    padding: 18px 20px;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    background: #ffffff;
    margin-bottom: 18px;
    border-left: 4px solid #0969da;
  }
  .step-card h3 {
    margin-top: 0;
    margin-bottom: 10px;
    font-size: 1.12rem;
    color: #0969da;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .step-num {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 26px;
    height: 26px;
    border-radius: 50%;
    background: #0969da;
    color: #ffffff;
    font-size: 0.9rem;
    font-weight: 700;
    flex-shrink: 0;
  }
  .wound-figure {
    text-align: center;
    margin: 16px auto 4px;
    padding: 10px;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    background: #fafbfc;
    max-width: 560px;
  }
  .wound-figure img {
    max-width: 100%;
    height: auto;
    border-radius: 6px;
    display: block;
    margin: 0 auto;
  }
  .wound-figure figcaption {
    margin-top: 8px;
    font-size: 0.88rem;
    color: #57606a;
    font-style: italic;
  }
  .wound-two-col {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 14px;
    margin: 14px 0;
  }
  .wound-subcard {
    padding: 14px 16px;
    border: 1px solid #d0d7de;
    border-radius: 6px;
    background: #f6f8fa;
  }
  .wound-subcard strong {
    display: block;
    color: #24292e;
    margin-bottom: 4px;
  }
  .wound-alert-danger {
    padding: 14px 18px;
    border-radius: 6px;
    margin: 12px 0;
    background-color: #ffebe9;
    border-left: 4px solid #cf222e;
  }
  .wound-alert-warning {
    padding: 16px 20px;
    border-radius: 6px;
    margin: 22px 0 8px;
    background-color: #fff8c5;
    border-left: 4px solid #d4a72c;
  }
  #back-to-top {
    position: fixed;
    bottom: 24px;
    right: 24px;
    width: 42px;
    height: 42px;
    border-radius: 50%;
    border: none;
    background: #0969da;
    color: #ffffff;
    font-size: 1.2rem;
    cursor: pointer;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.18);
    display: none;
    z-index: 999;
  }
</style>

<div id="read-progress-bar"></div>
<button id="back-to-top" title="Lên đầu trang" aria-label="Lên đầu trang">↑</button>

<div class="wound-content" id="article-body">

  <!-- Thanh thông tin: Lượt xem, Lượt đọc, Thời gian đọc & Cỡ chữ -->
  <div class="med-meta-bar">
    <div class="med-meta-group">
      <span class="med-meta-item">
        👁️ <strong>Lượt xem:</strong> <span id="page-view-count" class="med-badge">Đang tải...</span>
      </span>
      <span class="med-meta-item">
        📖 <strong>Lượt đọc:</strong> <span id="page-read-count" class="med-badge">Đang tải...</span>
      </span>
      <span class="med-meta-item">
        ⏱️ <strong>Thời gian đọc:</strong> <span id="reading-time" class="med-badge">Đang tính...</span>
      </span>
    </div>
    <div class="font-controls" aria-label="Điều chỉnh cỡ chữ">
      <span>Cỡ chữ:</span>
      <button type="button" id="font-dec" title="Giảm cỡ chữ">A-</button>
      <button type="button" id="font-inc" title="Tăng cỡ chữ">A+</button>
    </div>
  </div>

  <div class="wound-lead">
    <strong>Chăm sóc vết thương tại nhà đúng cách</strong> giúp vết thương nhanh lành và giảm thiểu nguy cơ nhiễm trùng. Dưới đây là quy trình chi tiết bạn có thể dễ dàng thực hiện.
  </div>

  <!-- Mục lục nhanh -->
  <nav class="wound-toc" aria-label="Mục lục nhanh">
    <strong>📌 Chuyển nhanh đến bước:</strong>
    <div class="wound-toc-links">
      <a href="#buoc-1">1. Chuẩn bị &amp; Vệ sinh tay</a>
      <a href="#buoc-2">2. Làm sạch vết thương</a>
      <a href="#buoc-3">3. Thay băng</a>
      <a href="#buoc-4">4. Theo dõi dấu hiệu</a>
      <a href="#buoc-5">5. Vệ sinh xung quanh</a>
      <a href="#luu-y">Lưu ý quan trọng</a>
    </div>
  </nav>

  <!-- Bước 1 -->
  <div class="step-card" id="buoc-1">
    <h3><span class="step-num">1</span> Chuẩn bị dụng cụ và vệ sinh tay</h3>
    <p><strong>Dụng cụ cần thiết:</strong></p>
    <ul>
      <li>Gạc vô trùng.</li>
      <li>Băng dính y tế.</li>
      <li>Dung dịch sát khuẩn (<strong>nước muối sinh lý</strong>, dung dịch <strong>povidone-iodine</strong>; <em>cồn 70 độ</em> chỉ dùng để sát khuẩn tay hoặc kéo/dụng cụ sạch).</li>
      <li>Kéo sạch.</li>
      <li>Găng tay y tế (nếu có).</li>
    </ul>
    <figure class="wound-figure">
      <img src="{{ '/assets/img/dcvt.png' | relative_url }}" alt="Dụng cụ rửa vết thương tại nhà">
      <figcaption>Hình 1: Các dụng cụ cơ bản cần chuẩn bị trước khi rửa và thay băng vết thương.</figcaption>
    </figure>
    <p style="margin-top: 14px; margin-bottom: 0;"><strong>Vệ sinh tay:</strong> Rửa tay sạch bằng xà phòng và nước hoặc sử dụng dung dịch sát khuẩn tay trước khi tiếp xúc với vết thương và dụng cụ.</p>
  </div>

  <!-- Bước 2 -->
  <div class="step-card" id="buoc-2">
    <h3><span class="step-num">2</span> Làm sạch vết thương</h3>
    <ul style="margin-bottom: 0;">
      <li>Dùng <strong>nước muối sinh lý</strong> hoặc dung dịch sát khuẩn dịu nhẹ (như povidone-iodine) để rửa sạch vết thương.</li>
      <li><strong>Không sử dụng cồn 70 độ hoặc oxy già (hydrogen peroxide)</strong> trực tiếp lên vết thương hở vì có thể làm tổn thương mô lành và gây đau rát.</li>
    </ul>
  </div>

  <!-- Bước 3 -->
  <div class="step-card" id="buoc-3">
    <h3><span class="step-num">3</span> Thay băng vết thương</h3>
    <ul>
      <li>Sau khi làm sạch, dùng <strong>gạc sạch thấm khô</strong> nhẹ nhàng vùng vết thương.</li>
      <li>Sử dụng băng gạc vô trùng phù hợp với từng loại vết thương:</li>
    </ul>
    <div class="wound-two-col">
      <div class="wound-subcard">
        <strong>✅ Vết thương nhỏ, khô</strong>
        Có thể để hở cho thoáng hoặc dùng băng dính y tế che nhẹ.
      </div>
      <div class="wound-subcard">
        <strong>💧 Vết thương lớn, có dịch</strong>
        Dùng gạc vô trùng thấm hút và cố định lại bằng băng dính y tế.
      </div>
    </div>
    <p style="margin-bottom: 0;"><strong>Lịch thay băng định kỳ:</strong> Thay băng <strong>hàng ngày</strong> hoặc thay ngay khi băng bị ướt, bẩn.</p>
  </div>

  <!-- Bước 4 -->
  <div class="step-card" id="buoc-4" style="border-left-color: #cf222e;">
    <h3 style="color: #cf222e;"><span class="step-num" style="background: #cf222e;">4</span> Theo dõi tình trạng vết thương</h3>
    <p>Quan sát kỹ quá trình lành thương mỗi lần thay băng:</p>
    <div class="wound-alert-danger">
      <strong>⚠️ Dấu hiệu nhiễm trùng cần tái khám ngay:</strong> Sưng, đỏ lan rộng, chảy mủ, hoặc có mùi hôi bất thường từ vết thương. Nếu vết thương không lành hoặc có dấu hiệu khác lạ, hãy liên hệ ngay với bác sĩ.
    </div>
    <figure class="wound-figure">
      <img src="{{ '/assets/img/vtbc.png' | relative_url }}" alt="Hình ảnh minh họa vết thương nhiễm trùng">
      <figcaption>Hình 2: Nhận biết sớm các dấu hiệu bất thường và nhiễm trùng tại vết thương.</figcaption>
    </figure>
  </div>

  <!-- Bước 5 -->
  <div class="step-card" id="buoc-5">
    <h3><span class="step-num">5</span> Duy trì vệ sinh vùng xung quanh vết thương</h3>
    <p style="margin-bottom: 0;">Làm sạch vùng da lành xung quanh vết thương bằng nước sạch và xà phòng dịu nhẹ để ngăn vi khuẩn từ khu vực bên ngoài xâm nhập vào bên trong.</p>
  </div>

  <!-- Lưu ý quan trọng -->
  <div class="wound-alert-warning" id="luu-y">
    <h3 style="margin-top: 0; margin-bottom: 8px; font-size: 1.08rem;">📌 Lưu ý quan trọng</h3>
    <ul style="margin: 0; padding-left: 20px;">
      <li><strong>Không tự ý dùng thuốc kháng sinh hoặc thuốc bôi</strong> lên vết thương mà không có chỉ định của bác sĩ.</li>
      <li>Tránh để vết thương bị va chạm mạnh, cọ xát hoặc tiếp xúc với nước bẩn.</li>
    </ul>
  </div>

</div>

<script>
  (function () {
    const contentEl = document.getElementById('article-body');

    // 1. Điều chỉnh cỡ chữ (A- / A+)
    let currentSize = 16;
    const decBtn = document.getElementById('font-dec');
    const incBtn = document.getElementById('font-inc');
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

    // 2. Thanh tiến trình đọc & Nút lên đầu trang
    const progressBar = document.getElementById('read-progress-bar');
    const backToTop = document.getElementById('back-to-top');
    window.addEventListener('scroll', () => {
      const scrollTop = window.scrollY || document.documentElement.scrollTop;
      const docHeight = document.documentElement.scrollHeight - window.innerHeight;
      if (progressBar && docHeight > 0) {
        progressBar.style.width = Math.min(100, (scrollTop / docHeight) * 100) + '%';
      }
      if (backToTop) {
        backToTop.style.display = scrollTop > 350 ? 'block' : 'none';
      }
    }, { passive: true });

    if (backToTop) {
      backToTop.addEventListener('click', () => {
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });
    }

    // 3. Tự động tính thời gian đọc (chuẩn 200 từ/phút)
    const timeEl = document.getElementById('reading-time');
    if (contentEl && timeEl) {
      const text = contentEl.innerText || contentEl.textContent || '';
      const words = text.trim().split(/\s+/).filter(Boolean).length;
      const minutes = Math.max(1, Math.ceil(words / 200));
      timeEl.textContent = `~${minutes} phút`;
    }

    // 4. Đếm Lượt xem & Lượt đọc thực sự trên GitHub Pages
    const hostKey = window.location.hostname.replace(/[^a-z0-9]+/gi, '-').toLowerCase() || 'github-wound';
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
