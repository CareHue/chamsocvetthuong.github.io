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

  /* Lưới thẻ 2 cột */
  .npwt-two-col {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 16px;
    margin: 18px 0;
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

  /* Hộp tác dụng sinh học */
  .npwt-effect-box {
    padding: 14px 18px;
    background: #dafbe1;
    border-left: 4px solid #1a7f37;
    border-radius: 6px;
    margin: 16px 0;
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
    margin: 18px auto;
    padding: 10px;
    border: 1px solid #d0d7de;
    border-radius: 8px;
    background: #fafbfc;
    max-width: 680px;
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
