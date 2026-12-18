---
layout: page
title: "Chăm sóc sau phẫu thuật"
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
  .postop-content {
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
  /* Mục lục nhanh */
  .postop-toc {
    background: #f0f7ff;
    border: 1px solid #b6d4fe;
    border-radius: 8px;
    padding: 14px 18px;
    margin-bottom: 26px;
  }
  .postop-toc strong {
    display: block;
    margin-bottom: 8px;
    color: #0969da;
  }
  .postop-toc-links {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
  .postop-toc-links a {
    padding: 4px 12px;
    background: #ffffff;
    border: 1px solid #b6d4fe;
    border-radius: 999px;
    color: #0969da;
    text-decoration: none;
    font-size: 0.88rem;
  }
  .postop-toc-links a:hover {
    background: #0969da;
    color: #ffffff;
  }
  /* Thẻ nội dung & Cảnh báo */
  .postop-card {
    padding: 18px 20px;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    background: #ffffff;
    margin: 18px 0;
  }
  .postop-alert-danger {
    padding: 16px 20px;
    border-radius: 8px;
    margin: 18px 0;
    background-color: #ffebe9;
    border-left: 4px solid #cf222e;
  }
  .postop-alert-warning {
    padding: 16px 20px;
    border-radius: 8px;
    margin: 18px 0;
    background-color: #fff8c5;
    border-left: 4px solid #d4a72c;
  }
  .postop-alert-success {
    padding: 14px 18px;
    border-radius: 8px;
    margin: 16px 0;
    background-color: #dafbe1;
    border-left: 4px solid #1a7f37;
  }
  /* Công cụ tính Protein */
  .protein-calc {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 10px;
    padding: 12px 16px;
    background: #f6f8fa;
    border: 1px solid #d0d7de;
    border-radius: 6px;
    margin: 12px 0;
  }
  .protein-calc input {
    width: 90px;
    padding: 6px 10px;
    border: 1px solid #d0d7de;
    border-radius: 4px;
    font-size: 0.95rem;
  }
  .protein-calc-result {
    font-weight: 600;
    color: #0969da;
  }
  /* Lưới ảnh & Video */
  .postop-grid-2 {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 16px;
    margin: 16px 0;
  }
  .postop-figure {
    text-align: center;
    margin: 14px auto;
    padding: 10px;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    background: #fafbfc;
    max-width: 580px;
  }
  .postop-figure img {
    max-width: 100%;
    height: auto;
    border-radius: 6px;
    display: block;
    margin: 0 auto;
  }
  .postop-figure figcaption {
    margin-top: 8px;
    font-size: 0.88rem;
    color: #57606a;
    font-style: italic;
  }
  .video-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 20px;
    margin: 18px 0 24px;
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
    font-size: 0.9rem;
    text-align: center;
    color: #57606a;
  }
  /* Nút cuộn lên đầu trang */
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
  #back-to-top:hover {
    background: #0550ae;
  }
</style>

<div id="read-progress-bar"></div>
<button id="back-to-top" title="Lên đầu trang" aria-label="Lên đầu trang">↑</button>

<div class="postop-content" id="article-body">

  <!-- Thanh thông tin & Cỡ chữ -->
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

  <!-- Mục lục điều hướng nhanh -->
  <nav class="postop-toc" aria-label="Mục lục nhanh">
    <strong>📌 Đi nhanh đến nội dung:</strong>
    <div class="postop-toc-links">
      <a href="#cham-soc-da">1. Chăm sóc da</a>
      <a href="#dau-hieu-bat-thuong">2. Dấu hiệu bất thường</a>
      <a href="#van-dong">3. Vận động &amp; Video</a>
      <a href="#dinh-duong">4. Dinh dưỡng hồi phục</a>
      <a href="#tranh-thuc-pham">5. Thực phẩm cần tránh</a>
    </div>
  </nav>

  <!-- 1. Chăm sóc da -->
  <h2 id="cham-soc-da">1. Chăm sóc da sau phẫu thuật</h2>
  <div class="postop-card">
    <ul style="margin: 0;">
      <li><strong>Giữ vết mổ sạch và khô:</strong> Tránh để nước tiếp xúc trực tiếp với vùng da vừa phẫu thuật trong thời gian đầu.</li>
      <li><strong>Theo dõi dấu hiệu nhiễm trùng:</strong> Nếu có các dấu hiệu <em>sưng, nóng, đỏ, đau tăng, chảy dịch bất thường hoặc sốt</em>, cần báo ngay cho nhân viên y tế.</li>
      <li><strong>Dưỡng ẩm da xung quanh vùng phẫu thuật:</strong> Giúp da không bị khô, nứt nẻ, nhưng <strong>tránh bôi trực tiếp lên vết mổ</strong>.</li>
      <li><strong>Tránh tác động mạnh:</strong> Không gãi, kéo căng hay chà xát lên vùng vết thương.</li>
    </ul>
  </div>

  <hr>

  <!-- 2. Dấu hiệu bất thường -->
  <h2 id="dau-hieu-bat-thuong">2. Nhận biết các dấu hiệu bất thường khi hút áp lực âm (VAC)</h2>
  <div class="postop-alert-danger">
    <p style="margin-top: 0;"><strong>⚠️ Báo ngay cho nhân viên y tế nếu xuất hiện một trong các dấu hiệu sau:</strong></p>
    <ul style="margin-bottom: 0;">
      <li>Đau mới xuất hiện hoặc cơn đau ngày càng tăng quanh vết thương, vết mổ hoặc vị trí làm VAC.</li>
      <li><strong>Sốt từ 38°C trở lên.</strong></li>
      <li>Cảm thấy không khỏe: buồn nôn/nôn, choáng váng, chóng mặt hoặc mệt mỏi nhiều.</li>
      <li>Sưng, nóng, đau, đỏ hoặc ngứa nhiều hơn xung quanh vị trí đặt VAC.</li>
      <li>Có <strong>mùi hôi khó chịu</strong> từ băng hoặc bình chứa dịch.</li>
      <li>Dịch trong ống hoặc bình chứa trở nên đặc hơn, đổi màu hoặc lượng dịch thoát ra tăng đột ngột.</li>
      <li><strong>Chảy máu nhiều:</strong> băng thấm máu liên tục hoặc có dấu hiệu chảy máu không kiểm soát được.</li>
      <li>Thiết bị gặp sự cố do pin yếu, ống bị tắc hoặc lắp đặt không đúng cách.</li>
    </ul>
  </div>

  <hr>

  <!-- 3. Vận động -->
  <h2 id="van-dong">3. Chế độ vận động khi sử dụng hệ thống hút áp lực âm</h2>
  <ul>
    <li>Duy trì vận động nhẹ nhàng để lưu thông máu tốt hơn, hỗ trợ quá trình lành vết thương. Tránh hoạt động mạnh có thể làm lệch hoặc bong miếng dán.</li>
    <li>Đi lại chậm rãi, có hỗ trợ nếu cần thiết, <strong>tránh té ngã</strong> do dây nối của hệ thống.</li>
    <li>Tham khảo ý kiến bác sĩ về các bài tập phù hợp, đặc biệt nếu vết thương ở chân hoặc vùng dễ chịu áp lực.</li>
    <li>Ưu tiên các cử động nhẹ nhàng như: <strong>co duỗi các khớp, xoay cổ chân, hoặc nâng chân nhẹ</strong> để duy trì tuần hoàn.</li>
    <li>Có thể tập trên giường hoặc khi ngồi để tránh áp lực lên vết thương. Tránh nằm hoặc ngồi lâu một tư thế nhằm hạn chế cứng khớp và loét do tỳ đè.</li>
    <li><strong>Không nâng vật nặng</strong> hoặc thực hiện động tác kéo căng vùng da bị tổn thương.</li>
  </ul>

  <h3>Video hướng dẫn bài tập vận động</h3>
  <div class="video-grid">
    <div>
      <div class="video-wrapper">
        <iframe src="https://www.youtube.com/embed/TPIXfvZj24I" title="Bài tập vận động 1" allowfullscreen></iframe>
      </div>
      <p class="video-caption">Bài tập vận động 1 (<a href="https://www.youtube.com/watch?v=TPIXfvZj24I" target="_blank" rel="noopener">Mở trên YouTube</a>)</p>
    </div>
    <div>
      <div class="video-wrapper">
        <iframe src="https://www.youtube.com/embed/AdfCXTtCVTk" title="Bài tập vận động 2" allowfullscreen></iframe>
      </div>
      <p class="video-caption">Bài tập vận động 2 (<a href="https://www.youtube.com/watch?v=AdfCXTtCVTk" target="_blank" rel="noopener">Mở trên YouTube</a>)</p>
    </div>
  </div>

  <hr>

  <!-- 4. Dinh dưỡng -->
  <h2 id="dinh-duong">4. Chế độ dinh dưỡng sau phẫu thuật</h2>
  <p>Chế độ dinh dưỡng hợp lý sau phẫu thuật hút áp lực âm vết thương phần mềm đóng vai trò thiết yếu giúp mô nhanh tái tạo và giảm nguy cơ nhiễm trùng:</p>

  <h3>4.1. Protein (Chất đạm)</h3>
  <ul>
    <li><strong>Tầm quan trọng:</strong> Tái tạo mô mới và hình thành collagen — yếu tố cốt lõi giúp liền vết thương.</li>
    <li><strong>Nguồn cung cấp:</strong> Thịt gà, thịt bò, cá, trứng, sữa, các loại đậu hạt và sản phẩm từ đậu nành.</li>
    <li><strong>Khuyến cáo:</strong> Bổ sung khoảng <strong>1,5 – 2g protein/kg cân nặng mỗi ngày</strong>.</li>
  </ul>
  <div class="protein-calc">
    <label for="weight-input"><strong>🧮 Tính nhanh lượng Protein/ngày:</strong> Cân nặng của bạn (kg)</label>
    <input type="number" id="weight-input" min="20" max="200" placeholder="VD: 60">
    <span id="protein-result" class="protein-calc-result">→ Nhập cân nặng để xem khuyến nghị</span>
  </div>
  <figure class="postop-figure">
    <img src="{{ '/assets/img/D.png' | relative_url }}" alt="Thực phẩm giàu protein">
    <figcaption>Các nguồn thực phẩm giàu protein hỗ trợ lành vết thương.</figcaption>
  </figure>

  <h3>4.2. Vitamin và khoáng chất</h3>
  <div class="postop-grid-2">
    <div class="postop-card" style="margin: 0;">
      <strong>🍊 Vitamin C</strong><br>
      Hỗ trợ tổng hợp collagen và tăng cường miễn dịch. Có nhiều trong cam, quýt, kiwi, dâu tây, ớt chuông và rau xanh.
    </div>
    <div class="postop-card" style="margin: 0;">
      <strong>🥕 Vitamin A</strong><br>
      Tăng cường tái tạo mô và thúc đẩy lành vết thương. Có trong gan động vật, cà rốt, khoai lang, rau lá xanh đậm.
    </div>
    <div class="postop-card" style="margin: 0;">
      <strong>🦪 Kẽm (Zinc)</strong><br>
      Cần thiết cho sự phát triển tế bào và phục hồi mô. Có trong thịt đỏ, hải sản, hạt chia, đậu lăng.
    </div>
    <div class="postop-card" style="margin: 0;">
      <strong>☀️ Vitamin D</strong><br>
      Duy trì sức khỏe xương khớp và hỗ trợ miễn dịch. Có qua ánh sáng mặt trời, cá hồi, cá ngừ và thực phẩm bổ sung.
    </div>
  </div>
  <figure class="postop-figure">
    <img src="{{ '/assets/img/RQ.png' | relative_url }}" alt="Thực phẩm giàu vitamin và khoáng chất">
    <figcaption>Rau củ và trái cây giàu vitamin, khoáng chất thiết yếu.</figcaption>
  </figure>

  <h3>4.3. Chất béo lành mạnh</h3>
  <ul>
    <li><strong>Tầm quan trọng:</strong> Cung cấp năng lượng, hỗ trợ hấp thu vitamin tan trong dầu (A, D, E, K) và duy trì sức khỏe màng tế bào.</li>
    <li><strong>Nguồn cung cấp:</strong> Dầu olive, dầu hạt lanh, hạt chia, quả bơ và các loại cá béo (cá hồi, cá ngừ).</li>
  </ul>
  <div class="postop-grid-2">
    <figure class="postop-figure" style="margin: 0;">
      <img src="{{ '/assets/img/CB.png' | relative_url }}" alt="Nguồn chất béo lành mạnh 1">
      <figcaption>Nhóm chất béo lành mạnh (1).</figcaption>
    </figure>
    <figure class="postop-figure" style="margin: 0;">
      <img src="{{ '/assets/img/CB1.png' | relative_url }}" alt="Nguồn chất béo lành mạnh 2">
      <figcaption>Nhóm chất béo lành mạnh (2).</figcaption>
    </figure>
  </div>

  <h3>4.4. Tinh bột (Carbohydrate tốt)</h3>
  <ul>
    <li><strong>Tầm quan trọng:</strong> Cung cấp nguồn năng lượng ổn định cho cơ thể trong suốt quá trình hồi phục.</li>
    <li><strong>Nguồn cung cấp:</strong> Gạo lứt, khoai lang, bánh mì nguyên cám, yến mạch, các loại đậu và ngũ cốc nguyên hạt.</li>
  </ul>
  <figure class="postop-figure">
    <img src="{{ '/assets/img/TB.png' | relative_url }}" alt="Thực phẩm giàu tinh bột tốt">
    <figcaption>Các nguồn tinh bột nguyên cám giàu năng lượng và chất xơ.</figcaption>
  </figure>

  <h3>4.5. Hydrat hóa (Uống đủ nước)</h3>
  <div class="postop-alert-success">
    <strong>💧 Khuyến cáo:</strong> Uống đủ nước để thúc đẩy tuần hoàn máu, vận chuyển dưỡng chất tới mô tổn thương — trung bình từ <strong>2 – 2,5 lít mỗi ngày</strong> (tùy tình trạng cơ thể và chỉ định của bác sĩ).
  </div>

  <hr>

  <!-- 5. Tránh thực phẩm có hại & Bổ sung -->
  <h2 id="tranh-thuc-pham">5. Thực phẩm cần tránh &amp; Thực phẩm bổ sung</h2>
  <div class="postop-alert-warning">
    <h3 style="margin-top: 0; font-size: 1.05rem;">⛔ Tránh các thực phẩm có hại</h3>
    <ul style="margin-bottom: 0;">
      <li><strong>Đường:</strong> Lượng đường cao làm chậm quá trình lành vết thương và gia tăng phản ứng viêm.</li>
      <li><strong>Thực phẩm chế biến sẵn, nhiều chất béo xấu:</strong> Gây viêm và làm giảm khả năng phục hồi mô.</li>
      <li><strong>Rượu và thuốc lá:</strong> Làm suy giảm miễn dịch và kéo dài thời gian lành vết thương.</li>
    </ul>
  </div>

  <div class="postop-card">
    <h3 style="margin-top: 0; font-size: 1.05rem; color: #0969da;">💊 Thực phẩm bổ sung</h3>
    <p style="margin-bottom: 0;">Nếu cần thiết, bác sĩ có thể chỉ định bổ sung thêm vitamin và khoáng chất (đặc biệt là <strong>vitamin C, kẽm</strong> và các chất chống oxy hóa) để tăng tốc độ hồi phục.</p>
  </div>

</div>

<script>
  (function () {
    const contentEl = document.getElementById('article-body');

    // 1. Điều chỉnh cỡ chữ cho người đọc (A- / A+)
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

    // 2. Công cụ tính nhanh lượng Protein khuyến cáo (1.5 - 2g/kg)
    const weightInput = document.getElementById('weight-input');
    const proteinResult = document.getElementById('protein-result');
    if (weightInput && proteinResult) {
      weightInput.addEventListener('input', () => {
        const w = parseFloat(weightInput.value);
        if (!isNaN(w) && w >= 20 && w <= 200) {
          const minP = Math.round(w * 1.5);
          const maxP = Math.round(w * 2.0);
          proteinResult.textContent = `→ Nên bổ sung khoảng ${minP} – ${maxP}g protein/ngày`;
        } else {
          proteinResult.textContent = '→ Nhập cân nặng hợp lệ (20–200 kg)';
        }
      });
    }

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
        backToTop.style.display = scrollTop > 350 ? 'block' : 'none';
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
    const hostKey = window.location.hostname.replace(/[^a-z0-9]+/gi, '-').toLowerCase() || 'github-postop';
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
