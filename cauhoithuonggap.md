---
layout: page
title: "Câu hỏi thường gặp"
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
  .faq-content {
    line-height: 1.7;
    color: #24292e;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    font-size: 16px;
  }
  /* Thanh thông tin Lượt xem, Lượt đọc, Thời gian đọc & Cỡ chữ */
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
  /* Hộp công cụ tìm kiếm & Lọc chủ đề */
  .faq-controls {
    background: #f6f8fa;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    padding: 16px;
    margin-bottom: 20px;
  }
  .faq-search-wrap {
    position: relative;
    margin-bottom: 12px;
  }
  .faq-search-box {
    width: 100%;
    padding: 10px 38px 10px 14px;
    font-size: 0.98rem;
    border: 1px solid #d0d7de;
    border-radius: 6px;
    box-sizing: border-box;
    outline: none;
  }
  .faq-search-box:focus {
    border-color: #0969da;
    box-shadow: 0 0 0 3px rgba(9, 105, 218, 0.15);
  }
  .faq-clear-btn {
    position: absolute;
    right: 8px;
    top: 50%;
    transform: translateY(-50%);
    border: none;
    background: transparent;
    font-size: 1.2rem;
    color: #57606a;
    cursor: pointer;
    display: none;
    padding: 2px 6px;
  }
  .faq-clear-btn:hover { color: #cf222e; }
  .faq-toolbar {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
  }
  .faq-filters {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
  .faq-filter-btn, .faq-toggle-btn {
    padding: 6px 12px;
    border: 1px solid #d0d7de;
    border-radius: 999px;
    background: #ffffff;
    color: #24292e;
    font-size: 0.85rem;
    cursor: pointer;
    transition: all 0.2s;
  }
  .faq-filter-btn:hover, .faq-toggle-btn:hover {
    background: #eaeef2;
  }
  .faq-filter-btn.active {
    background: #0969da;
    color: #ffffff;
    border-color: #0969da;
    font-weight: 600;
  }
  /* Danh sách Accordion Hỏi đáp */
  .faq-item {
    border: 1px solid #d0d7de;
    border-radius: 8px;
    margin-bottom: 12px;
    background: #ffffff;
    overflow: hidden;
    transition: border-color 0.2s, box-shadow 0.2s;
  }
  .faq-item[open] {
    border-color: #0969da;
    box-shadow: 0 2px 8px rgba(9, 105, 218, 0.08);
  }
  .faq-item summary {
    padding: 14px 18px;
    font-weight: 600;
    cursor: pointer;
    list-style: none;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #ffffff;
    user-select: none;
  }
  .faq-item summary:hover {
    background: #f8fafc;
  }
  .faq-item summary::-webkit-details-marker { display: none; }
  .faq-item summary::after {
    content: "+";
    font-size: 1.35rem;
    color: #0969da;
    font-weight: 400;
    margin-left: 12px;
    flex-shrink: 0;
  }
  .faq-item[open] summary::after {
    content: "−";
  }
  .faq-body {
    padding: 14px 18px 16px;
    border-top: 1px solid #eaeef2;
  }
  .faq-cat-tag {
    display: inline-block;
    font-size: 0.75rem;
    padding: 2px 8px;
    border-radius: 999px;
    background: #eff1f3;
    color: #57606a;
    margin-bottom: 8px;
  }
  /* Lưới hình ảnh hướng dẫn tắm */
  .faq-img-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 12px;
    margin: 12px 0;
  }
  .faq-figure {
    text-align: center;
    margin: 10px 0;
    padding: 8px;
    border: 1px solid #d0d7de;
    border-radius: 6px;
    background: #fafbfc;
  }
  .faq-figure img {
    max-width: 100%;
    height: auto;
    border-radius: 4px;
    display: block;
    margin: 0 auto;
  }
  .faq-figure figcaption {
    margin-top: 6px;
    font-size: 0.85rem;
    color: #57606a;
  }
  /* Hộp cảnh báo & hỗ trợ */
  .faq-note-box {
    padding: 12px 16px;
    background: #fff8c5;
    border-left: 4px solid #d4a72c;
    border-radius: 4px;
    margin-top: 10px;
  }
  .faq-support-box {
    margin-top: 24px;
    padding: 16px 20px;
    background: #f0f7ff;
    border: 1px solid #b6d4fe;
    border-left: 4px solid #0969da;
    border-radius: 8px;
  }
  /* Đánh giá độ hữu ích */
  .faq-feedback {
    margin-top: 14px;
    padding-top: 10px;
    border-top: 1px dashed #d0d7de;
    font-size: 0.85rem;
    color: #57606a;
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }
  .faq-fb-btn {
    padding: 3px 10px;
    border: 1px solid #d0d7de;
    border-radius: 4px;
    background: #fff;
    cursor: pointer;
    font-size: 0.82rem;
  }
  .faq-fb-btn:hover { background: #f6f8fa; }
  .faq-empty {
    text-align: center;
    padding: 28px 16px;
    color: #57606a;
    background: #f6f8fa;
    border: 1px dashed #d0d7de;
    border-radius: 8px;
    display: none;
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
  #back-to-top:hover { background: #0550ae; }
</style>

<div id="read-progress-bar"></div>
<button id="back-to-top" title="Lên đầu trang" aria-label="Lên đầu trang">↑</button>

<div class="faq-content" id="article-body">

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

  <!-- Thanh tìm kiếm & Bộ lọc câu hỏi -->
  <div class="faq-controls">
    <div class="faq-search-wrap">
      <input type="text" id="faq-search" class="faq-search-box" placeholder="🔍 Nhập từ khóa để tìm câu hỏi (vd: tắm, đau, thay băng, tắt máy...)" aria-label="Tìm kiếm câu hỏi">
      <button type="button" id="faq-clear" class="faq-clear-btn" title="Xóa tìm kiếm" aria-label="Xóa tìm kiếm">×</button>
    </div>
    <div class="faq-toolbar">
      <div class="faq-filters" id="faq-filters">
        <button type="button" class="faq-filter-btn active" data-filter="all">Tất cả <span class="cat-count"></span></button>
        <button type="button" class="faq-filter-btn" data-filter="dieu-tri">Điều trị &amp; Thay băng <span class="cat-count"></span></button>
        <button type="button" class="faq-filter-btn" data-filter="sinh-hoat">Sinh hoạt hàng ngày <span class="cat-count"></span></button>
        <button type="button" class="faq-filter-btn" data-filter="an-toan">An toàn &amp; Sự cố <span class="cat-count"></span></button>
      </div>
      <div>
        <button type="button" class="faq-toggle-btn" id="faq-toggle-all">Mở tất cả</button>
      </div>
    </div>
  </div>

  <!-- Danh sách Hỏi đáp -->
  <div id="faq-list">

    <details class="faq-item" data-id="q1" data-category="dieu-tri" open>
      <summary>1. Liệu pháp hút áp lực âm được áp dụng trong bao lâu?</summary>
      <div class="faq-body">
        <span class="faq-cat-tag">Điều trị &amp; Thay băng</span>
        <p>Thời gian sử dụng liệu pháp hút áp lực âm phụ thuộc vào loại vết thương, mức độ nghiêm trọng và khả năng hồi phục của cơ thể. Nhân viên y tế sẽ đánh giá tình trạng cụ thể để đưa ra phác đồ điều trị phù hợp.</p>
        <div class="faq-feedback"></div>
      </div>
    </details>

    <details class="faq-item" data-id="q2" data-category="dieu-tri">
      <summary>2. Cảm giác khi sử dụng liệu pháp hút áp lực âm như thế nào?</summary>
      <div class="faq-body">
        <span class="faq-cat-tag">Điều trị &amp; Thay băng</span>
        <p>Hầu hết bệnh nhân chỉ cảm thấy lực hút nhẹ tại vết thương và thường không còn nhận thấy sau khoảng <strong>15 phút</strong>.</p>
        <p>Khi vết thương lành, có thể xuất hiện cảm giác nhói nhẹ hoặc ngứa, đây thường là dấu hiệu tích cực. Tuy nhiên, nếu cảm giác khó chịu kéo dài, hãy liên hệ ngay với nhân viên y tế.</p>
        <div class="faq-feedback"></div>
      </div>
    </details>

    <details class="faq-item" data-id="q3" data-category="dieu-tri">
      <summary>3. Tôi cần duy trì hệ thống máy hút áp lực âm hoạt động bao nhiêu giờ mỗi ngày?</summary>
      <div class="faq-body">
        <span class="faq-cat-tag">Điều trị &amp; Thay băng</span>
        <p>Hệ thống máy hút áp lực âm thường cần hoạt động liên tục <strong>24 giờ mỗi ngày</strong> để đạt hiệu quả tối ưu. Thời gian cụ thể có thể do nhân viên y tế chỉ định tùy theo tình trạng vết thương. Nếu cần tạm ngừng, hãy tham khảo ý kiến nhân viên y tế để đảm bảo an toàn.</p>
        <div class="faq-feedback"></div>
      </div>
    </details>

    <details class="faq-item" data-id="q4" data-category="dieu-tri">
      <summary>4. Bao lâu thì cần thay băng vết thương?</summary>
      <div class="faq-body">
        <span class="faq-cat-tag">Điều trị &amp; Thay băng</span>
        <p>Thời gian thay băng phụ thuộc vào tình trạng vết thương, thường là mỗi <strong>48–72 giờ</strong> (tối thiểu 3 lần/tuần). Trong một số trường hợp nhiễm trùng hoặc vết thương nhiều dịch, có thể cần thay băng thường xuyên hơn theo chỉ định của nhân viên y tế.</p>
        <div class="faq-feedback"></div>
      </div>
    </details>

    <details class="faq-item" data-id="q5" data-category="dieu-tri">
      <summary>5. Thay băng vết thương có gây đau không?</summary>
      <div class="faq-body">
        <span class="faq-cat-tag">Điều trị &amp; Thay băng</span>
        <p>Việc thay băng có thể gây cảm giác khó chịu hoặc đau nhẹ, đặc biệt nếu vết thương vẫn còn nhạy cảm hoặc chưa lành hoàn toàn. Cảm giác đau thường chỉ kéo dài trong thời gian ngắn khi nhân viên y tế thay băng. Nếu cảm thấy đau nhiều, hãy báo ngay với nhân viên y tế.</p>
        <div class="faq-feedback"></div>
      </div>
    </details>

    <details class="faq-item" data-id="q6" data-category="dieu-tri">
      <summary>6. Băng vết thương sẽ trông như thế nào khi hệ thống hoạt động?</summary>
      <div class="faq-body">
        <span class="faq-cat-tag">Điều trị &amp; Thay băng</span>
        <p>Khi hệ thống vận hành, băng vết thương có thể <strong>co lại hoặc nhăn nhẹ</strong> — điều này là hoàn toàn bình thường.</p>
        <div class="faq-feedback"></div>
      </div>
    </details>

    <details class="faq-item" data-id="q7" data-category="an-toan">
      <summary>7. Liệu pháp hút áp lực âm có an toàn không?</summary>
      <div class="faq-body">
        <span class="faq-cat-tag">An toàn &amp; Sự cố</span>
        <p>Liệu pháp hút áp lực âm là phương pháp điều trị an toàn và hiệu quả khi được sử dụng đúng cách và dưới sự giám sát của nhân viên y tế. Tuy nhiên, như bất kỳ liệu pháp nào, vẫn có thể có một số rủi ro hoặc tác dụng phụ như nhiễm trùng, tổn thương da hoặc cảm giác khó chịu.</p>
        <p>Nếu Ông/bà gặp bất kỳ vấn đề nào trong quá trình điều trị, hãy liên hệ ngay với nhân viên y tế để được tư vấn và điều chỉnh kịp thời.</p>
        <div class="faq-feedback"></div>
      </div>
    </details>

    <details class="faq-item" data-id="q8" data-category="sinh-hoat">
      <summary>8. Tôi có thể vận động không?</summary>
      <div class="faq-body">
        <span class="faq-cat-tag">Sinh hoạt hàng ngày</span>
        <p><strong>Có!</strong> Mục tiêu của liệu pháp hút áp lực âm là giúp bệnh nhân duy trì vận động nhiều nhất có thể. Mức độ vận động phụ thuộc vào vị trí vết thương và hướng dẫn của nhân viên y tế. Hãy tham khảo ý kiến nhân viên y tế về các bài tập phù hợp.</p>
        <div class="faq-feedback"></div>
      </div>
    </details>

    <details class="faq-item" data-id="q9" data-category="an-toan">
      <summary>9. Nếu hệ thống máy báo động thì sao?</summary>
      <div class="faq-body">
        <span class="faq-cat-tag">An toàn &amp; Sự cố</span>
        <p>Hệ thống sẽ hiển thị cảnh báo để mô tả vấn đề. Hầu hết các cảnh báo đều có thể giải quyết dễ dàng. Nhân viên y tế sẽ hướng dẫn bạn cách xử lý khi gặp cảnh báo từ máy.</p>
        <div class="faq-feedback"></div>
      </div>
    </details>

    <details class="faq-item" data-id="q10" data-category="sinh-hoat">
      <summary>10. Tôi có thể tắm rửa không? Hướng dẫn các bước cụ thể</summary>
      <div class="faq-body">
        <span class="faq-cat-tag">Sinh hoạt hàng ngày</span>
        <p><strong>Có thể tắm rửa</strong>, nhưng cần thực hiện đúng cách để đảm bảo an toàn và không ảnh hưởng đến hiệu quả điều trị:</p>
        <ul>
          <li>Chỉ được tắm vòi sen trong thời gian ngắn.</li>
          <li>Nếu băng che phủ vùng <strong>ghép da</strong>, tuyệt đối không được tắm cho đến khi bác sĩ cho phép.</li>
          <li>Nếu băng che phủ vết thương hoặc vết mổ, bạn chỉ nên tắm <strong>trước khi thay băng theo lịch trình</strong>.</li>
          <li>Hạn chế tối đa nước phun trực tiếp hoặc làm ướt băng gạc dù băng có lớp chống nước.</li>
        </ul>
        <p><strong>Các bước thực hiện trước và sau khi tắm:</strong></p>
        <ol>
          <li>Đóng kẹp ống trên ống túi tiết dịch và ống thoát nước.</li>
          <li>Chuyển liệu pháp sang chế độ <strong>Tạm dừng</strong>.
            <figure class="faq-figure" style="max-width: 360px;">
              <img src="{{ '/assets/img/T1.png' | relative_url }}" alt="Chuyển máy sang chế độ Tạm dừng">
              <figcaption>Bước 2: Chế độ Tạm dừng</figcaption>
            </figure>
          </li>
          <li>Ngắt kết nối hai ống và để thiết bị bên cạnh giường trong khi tắm.</li>
          <li>Sau khi tắm xong, kết nối lại hai ống.
            <div class="faq-img-grid" style="max-width: 600px;">
              <figure class="faq-figure">
                <img src="{{ '/assets/img/T2.png' | relative_url }}" alt="Kết nối lại ống - bước 1">
                <figcaption>Kết nối lại ống (1)</figcaption>
              </figure>
              <figure class="faq-figure">
                <img src="{{ '/assets/img/T3.png' | relative_url }}" alt="Kết nối lại ống - bước 2">
                <figcaption>Kết nối lại ống (2)</figcaption>
              </figure>
            </div>
          </li>
          <li><strong>Bắt đầu lại liệu pháp:</strong> Nếu dừng một khoảng thời gian, màn hình sẽ tự động khóa. Để mở khóa, nhấn giữ nút mở cho đến khi nút mở khóa xuất hiện, sau đó nhấn vào nút tạm dừng để tiếp tục sử dụng.</li>
        </ol>
        <div class="faq-feedback"></div>
      </div>
    </details>

    <details class="faq-item" data-id="q11" data-category="an-toan">
      <summary>11. Nếu lỡ tắt máy thì phải làm thế nào?</summary>
      <div class="faq-body">
        <span class="faq-cat-tag">An toàn &amp; Sự cố</span>
        <div class="faq-note-box">
          Nếu vô tình nhấn nút <strong>TẮT</strong>, bạn chỉ cần <strong>nhấn lại nút đó để bật máy lên</strong>. Hệ thống sẽ tự động khôi phục các cài đặt ban đầu và tiếp tục liệu pháp.
        </div>
        <div class="faq-feedback"></div>
      </div>
    </details>

  </div>

  <div id="faq-empty" class="faq-empty">
    😕 Không tìm thấy câu hỏi nào phù hợp với từ khóa của bạn. Hãy thử nhập từ khóa khác (ví dụ: <em>tắm</em>, <em>đau</em>, <em>thay băng</em>, <em>tắt máy</em>).
  </div>

  <!-- Hộp lưu ý hỗ trợ -->
  <div class="faq-support-box">
    <strong>📞 Bạn vẫn còn thắc mắc khác?</strong>
    <p style="margin: 6px 0 0;">Nếu tình trạng vết thương có diễn biến bất thường (sốt, sưng đỏ, chảy máu, có mùi hôi) hoặc bạn gặp khó khăn khi vận hành máy, hãy liên hệ trực tiếp với <strong>bác sĩ điều trị hoặc điều dưỡng phụ trách</strong> để được hướng dẫn kịp thời.</p>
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

    // 3. Tự động đếm số câu hỏi cho từng nút lọc
    const faqItems = document.querySelectorAll('.faq-item');
    const filterBtns = document.querySelectorAll('.faq-filter-btn');
    filterBtns.forEach((btn) => {
      const cat = btn.getAttribute('data-filter');
      const countEl = btn.querySelector('.cat-count');
      if (!countEl) return;
      const count = cat === 'all'
        ? faqItems.length
        : Array.from(faqItems).filter((item) => item.getAttribute('data-category') === cat).length;
      countEl.textContent = `(${count})`;
    });

    // 4. Tìm kiếm & Lọc câu hỏi theo chủ đề
    const searchInput = document.getElementById('faq-search');
    const clearBtn = document.getElementById('faq-clear');
    const emptyMsg = document.getElementById('faq-empty');
    const toggleAllBtn = document.getElementById('faq-toggle-all');
    let currentFilter = 'all';

    function applyFilters() {
      const keyword = (searchInput.value || '').trim().toLowerCase();
      clearBtn.style.display = keyword ? 'block' : 'none';
      let visibleCount = 0;

      faqItems.forEach((item) => {
        const category = item.getAttribute('data-category');
        const text = item.innerText.toLowerCase();
        const matchCat = currentFilter === 'all' || category === currentFilter;
        const matchText = !keyword || text.includes(keyword);

        if (matchCat && matchText) {
          item.style.display = '';
          visibleCount++;
          if (keyword) item.open = true;
        } else {
          item.style.display = 'none';
        }
      });

      emptyMsg.style.display = visibleCount === 0 ? 'block' : 'none';
    }

    searchInput.addEventListener('input', applyFilters);
    clearBtn.addEventListener('click', () => {
      searchInput.value = '';
      applyFilters();
      searchInput.focus();
    });

    filterBtns.forEach((btn) => {
      btn.addEventListener('click', () => {
        filterBtns.forEach((b) => b.classList.remove('active'));
        btn.classList.add('active');
        currentFilter = btn.getAttribute('data-filter');
        applyFilters();
      });
    });

    // Nút Mở tất cả / Thu gọn
    let allOpen = false;
    toggleAllBtn.addEventListener('click', () => {
      allOpen = !allOpen;
      faqItems.forEach((item) => {
        if (item.style.display !== 'none') item.open = allOpen;
      });
      toggleAllBtn.textContent = allOpen ? 'Thu gọn' : 'Mở tất cả';
    });

    // 5. Đánh giá "Thông tin có hữu ích không?" (Lưu trạng thái bằng localStorage)
    document.querySelectorAll('.faq-item').forEach((item) => {
      const qId = item.getAttribute('data-id');
      const box = item.querySelector('.faq-feedback');
      if (!box) return;

      const saved = localStorage.getItem('faq_fb_' + qId);
      if (saved === 'yes') {
        box.innerHTML = '<span>🙏 Cảm ơn bạn đã phản hồi thông tin hữu ích!</span>';
        return;
      } else if (saved === 'no') {
        box.innerHTML = '<span>💬 Cảm ơn bạn! Hãy liên hệ nhân viên y tế để được giải đáp chi tiết hơn.</span>';
        return;
      }

      box.innerHTML = `
        <span>Thông tin này có hữu ích không?</span>
        <button type="button" class="faq-fb-btn" data-val="yes">👍 Có</button>
        <button type="button" class="faq-fb-btn" data-val="no">👎 Chưa</button>
      `;
      box.querySelectorAll('.faq-fb-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          localStorage.setItem('faq_fb_' + qId, btn.dataset.val);
          box.innerHTML = btn.dataset.val === 'yes'
            ? '<span>🙏 Cảm ơn bạn đã phản hồi thông tin hữu ích!</span>'
            : '<span>💬 Cảm ơn bạn! Hãy liên hệ nhân viên y tế để được giải đáp chi tiết hơn.</span>';
        });
      });
    });

    // 6. Tự động tính thời gian đọc (tốc độ trung bình 200 từ/phút)
    const timeEl = document.getElementById('reading-time');
    if (contentEl && timeEl) {
      const text = contentEl.innerText || contentEl.textContent || '';
      const words = text.trim().split(/\s+/).filter(Boolean).length;
      const minutes = Math.max(1, Math.ceil(words / 200));
      timeEl.textContent = `~${minutes} phút`;
    }

    // 7. Đếm Lượt xem & Lượt đọc thực sự trên GitHub Pages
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
