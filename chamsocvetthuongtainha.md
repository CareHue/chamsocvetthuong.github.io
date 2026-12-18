---
layout: post
title: "Chăm sóc vết thương tại nhà"
---

<style>
  .wound-content {
    line-height: 1.7;
    color: #24292e;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  }
  /* Thanh thông tin Lượt xem, Lượt đọc, Thời gian đọc */
  .med-meta-bar {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 16px;
    padding: 10px 16px;
    background-color: #f6f8fa;
    border: 1px solid #d0d7de;
    border-radius: 6px;
    margin-bottom: 20px;
    font-size: 0.92rem;
    color: #57606a;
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
  .wound-lead {
    font-size: 1.05rem;
    padding: 15px 20px;
    background-color: #f0f7ff;
    border-left: 4px solid #0969da;
    border-radius: 4px;
    margin-bottom: 24px;
  }
  /* Thẻ từng bước quy trình */
  .step-card {
    position: relative;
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
  /* Lưới so sánh chọn băng */
  .wound-two-col {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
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
  /* Hộp cảnh báo */
  .wound-alert-danger {
    padding: 14px 18px;
    border-radius: 6px;
    margin-top: 12px;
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
</style>

<div class="wound-content" id="article-body">

  <!-- Thanh thông tin: Lượt xem, Lượt đọc & Thời gian đọc -->
  <div class="med-meta-bar">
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

  <div class="wound-lead">
    <strong>Chăm sóc vết thương tại nhà đúng cách</strong> giúp vết thương nhanh lành, giảm nguy cơ nhiễm trùng và hạn chế để lại sẹo.
  </div>

  <h2>Quy trình chăm sóc và theo dõi vết thương tại nhà</h2>

  <!-- Bước 1 -->
  <div class="step-card">
    <h3><span class="step-num">1</span> Chuẩn bị dụng cụ cần thiết</h3>
    <ul>
      <li>Bộ dụng cụ thay băng (nếu có).</li>
      <li>Băng, gạc vô trùng.</li>
      <li>Dung dịch sát khuẩn (như <strong>nước muối sinh lý</strong>, <strong>povidone-iodine</strong>; cồn 70 độ chỉ dùng sát khuẩn dụng cụ hoặc da lành).</li>
      <li>Xà phòng và nước sạch để rửa tay.</li>
    </ul>
    <figure class="wound-figure">
      <img src="{{ '/assets/img/DC.png' | relative_url }}" alt="Dụng cụ y tế chăm sóc vết thương tại nhà">
      <figcaption>Hình: Các dụng cụ y tế cơ bản cần chuẩn bị trước khi thay băng.</figcaption>
    </figure>
  </div>

  <!-- Bước 2 -->
  <div class="step-card">
    <h3><span class="step-num">2</span> Rửa tay sạch trước khi thực hiện</h3>
    <p style="margin-bottom: 0;">Trước khi chạm vào vết thương hoặc dụng cụ thay băng, hãy <strong>rửa tay kỹ bằng xà phòng và nước sạch</strong> để ngăn ngừa vi khuẩn xâm nhập gây nhiễm trùng.</p>
  </div>

  <!-- Bước 3 -->
  <div class="step-card">
    <h3><span class="step-num">3</span> Làm sạch vết thương</h3>
    <ul>
      <li>Dùng <strong>nước muối sinh lý</strong> hoặc dung dịch sát khuẩn dịu nhẹ như <strong>povidone-iodine</strong> để rửa sạch vết thương.</li>
      <li><strong>Không dùng cồn 70 độ hoặc oxy già (hydrogen peroxide)</strong> trực tiếp lên vết thương hở vì có thể làm tổn thương mô lành và gây đau rát.</li>
    </ul>
  </div>

  <!-- Bước 4 -->
  <div class="step-card">
    <h3><span class="step-num">4</span> Thay băng vết thương</h3>
    <ul>
      <li>Sau khi làm sạch, dùng <strong>gạc sạch thấm khô</strong> nhẹ nhàng vùng vết thương.</li>
      <li>Che phủ bằng băng gạc vô trùng phù hợp với tình trạng vết thương:</li>
    </ul>
    <div class="wound-two-col">
      <div class="wound-subcard">
        <strong>✅ Vết thương nhỏ, khô</strong>
        Có thể để hở hoặc che bằng băng dính y tế thông thoáng.
      </div>
      <div class="wound-subcard">
        <strong>💧 Vết thương lớn, có dịch</strong>
        Dùng gạc vô trùng thấm hút và cố định lại bằng băng dính y tế.
      </div>
    </div>
    <p style="margin-bottom: 0;"><strong>Lịch thay băng:</strong> Thay băng định kỳ <strong>hàng ngày</strong> hoặc ngay khi băng bị ướt, bẩn.</p>
  </div>

  <!-- Bước 5 -->
  <div class="step-card">
    <h3><span class="step-num">5</span> Duy trì vệ sinh vùng da xung quanh</h3>
    <p style="margin-bottom: 0;">Làm sạch vùng da lành xung quanh vết thương bằng nước sạch và xà phòng dịu nhẹ để hạn chế nguy cơ nhiễm trùng từ khu vực bên ngoài lan vào.</p>
  </div>

  <!-- Bước 6 -->
  <div class="step-card" style="border-left-color: #cf222e;">
    <h3 style="color: #cf222e;"><span class="step-num" style="background: #cf222e;">6</span> Theo dõi tình trạng vết thương</h3>
    <p>Quan sát tiến trình lành thương mỗi khi thay băng. Liên hệ ngay với nhân viên y tế hoặc tái khám sớm nếu thấy vết thương lâu lành hoặc xuất hiện các dấu hiệu nhiễm trùng sau:</p>
    <div class="wound-alert-danger">
      <strong>⚠️ Dấu hiệu cần tái khám ngay:</strong> Sưng đỏ lan rộng, đau tăng dần, chảy mủ, hoặc có mùi hôi bất thường từ vết thương.
    </div>
  </div>

  <!-- Lưu ý quan trọng -->
  <div class="wound-alert-warning">
    <h3 style="margin-top: 0; margin-bottom: 8px; font-size: 1.08rem;">📌 Lưu ý quan trọng</h3>
    <ul style="margin: 0; padding-left: 20px;">
      <li><strong>Không tự ý dùng thuốc kháng sinh hoặc thuốc bôi</strong> lên vết thương khi chưa có chỉ định của bác sĩ.</li>
      <li>Tránh để vết thương bị va chạm mạnh, cọ xát hoặc tiếp xúc với nước bẩn.</li>
    </ul>
  </div>

</div>

<script>
  (function () {
    // 1. Tự động tính thời gian đọc (tốc độ trung bình 200 từ/phút)
    const contentEl = document.getElementById('article-body');
    const timeEl = document.getElementById('reading-time');
    if (contentEl && timeEl) {
      const text = contentEl.innerText || contentEl.textContent || '';
      const words = text.trim().split(/\s+/).filter(Boolean).length;
      const minutes = Math.max(1, Math.ceil(words / 200));
      timeEl.textContent = `~${minutes} phút`;
    }

    // 2. Đếm Lượt xem & Lượt đọc thực sự trên GitHub Pages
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
