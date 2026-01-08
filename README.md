# NewBit-<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>NewBit • ꔘ ᗲ</title>
  <style>
    :root{
      --bg: #000000;
      --text: #ffffff;
      --muted: #a8b3c7;
      --accent: #2f8cff; /* 주요 파란색 */
      --card: rgba(255,255,255,0.03);
      --glass: rgba(255,255,255,0.04);
      --radius: 12px;
      --max-width: 1100px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: Inter, "Noto Sans KR", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background:var(--bg);
      color:var(--text);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.5;
      padding:40px 20px;
      display:flex;
      justify-content:center;
    }
    .wrap{
      width:100%;
      max-width:var(--max-width);
    }

    /* Header */
    header{
      display:flex;
      align-items:center;
      gap:18px;
      margin-bottom:28px;
    }
    .logo{
      width:64px;
      height:64px;
      border-radius:14px;
      background:linear-gradient(135deg,var(--accent), #1b6fe8);
      display:flex;
      align-items:center;
      justify-content:center;
      font-weight:800;
      font-size:20px;
      color:#fff;
      box-shadow:0 6px 20px rgba(47,140,255,0.12);
    }
    .brand{
      display:flex;
      flex-direction:column;
      gap:4px;
    }
    .brand .name{
      font-size:18px;
      font-weight:700;
      letter-spacing:1px;
    }
    .brand .tag{
      font-size:13px;
      color:var(--muted);
    }

    /* Main layout */
    .hero{
      background: linear-gradient(180deg, rgba(255,255,255,0.02), transparent);
      border-radius:var(--radius);
      padding:28px;
      border:1px solid rgba(255,255,255,0.04);
      margin-bottom:28px;
      display:flex;
      gap:28px;
      align-items:center;
    }
    .hero .left{
      flex:1;
      min-width:220px;
    }
    .hero .right{
      width:420px;
    }
    .hero h1{
      margin:0 0 10px 0;
      font-size:24px;
    }
    .hero .subtitle{
      color:var(--muted);
      font-size:14px;
    }

    /* Members grid */
    .members-grid{
      display:grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap:18px;
    }
    .member-card{
      background:var(--card);
      border-radius:12px;
      padding:14px;
      text-align:center;
      transition:transform .18s ease, box-shadow .18s ease;
      border:1px solid rgba(255,255,255,0.02);
      cursor:pointer;
    }
    .member-card:hover{
      transform:translateY(-6px);
      box-shadow:0 18px 40px rgba(47,140,255,0.06);
      border-color: rgba(47,140,255,0.12);
    }
    .avatar{
      width:100%;
      aspect-ratio: 1/1;
      border-radius:10px;
      overflow:hidden;
      background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      display:flex;
      align-items:center;
      justify-content:center;
    }
    .avatar img{
      width:100%;
      height:100%;
      object-fit:cover;
      display:block;
    }
    .member-name{
      margin-top:10px;
      font-weight:700;
      font-size:15px;
    }
    .member-role{
      margin-top:6px;
      color:var(--muted);
      font-size:12px;
    }

    /* Member detail sections */
    .details{
      margin-top:36px;
      display:flex;
      flex-direction:column;
      gap:28px;
    }
    .detail{
      background:var(--glass);
      padding:22px;
      border-radius:12px;
      border:1px solid rgba(255,255,255,0.03);
      display:flex;
      gap:20px;
      align-items:flex-start;
    }
    .detail .detail-left{
      width:320px;
      min-width:180px;
    }
    .detail .detail-left .big-img{
      width:100%;
      aspect-ratio: 3/4;
      border-radius:10px;
      overflow:hidden;
      background:#0b0b0b;
      display:flex;
      align-items:center;
      justify-content:center;
    }
    .detail .detail-left .big-img img{
      width:100%;
      height:100%;
      object-fit:cover;
      display:block;
    }
    .detail .detail-right{
      flex:1;
    }
    .detail .title{
      display:flex;
      align-items:baseline;
      gap:12px;
      margin-bottom:10px;
    }
    .detail .title h2{
      margin:0;
      font-size:22px;
    }
    .detail .meta{
      color:var(--muted);
      font-size:13px;
      margin-bottom:12px;
    }
    .detail .content{
      min-height:80px;
      color:var(--muted);
      font-size:14px;
      background:transparent;
    }

    /* footer */
    footer{
      margin-top:40px;
      text-align:center;
      color:var(--muted);
      font-size:13px;
    }

    /* responsiveness */
    @media(max-width:880px){
      .hero{flex-direction:column}
      .hero .right{width:100%}
      .detail{flex-direction:column}
      .detail .detail-left{width:100%}
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo">ꔘ ᗲ</div>
      <div class="brand">
        <div class="name">NewBit</div>
        <div class="tag">NewBit • 아이돌 그룹</div>
      </div>
    </header>

    <main>
      <!-- 그룹 소개 (비어 있음, 필요시 내용 추가) -->
      <section class="hero" id="group-intro">
        <div class="left">
          <h1><!-- 그룹 소개 제목(비워둠) --></h1>
          <div class="subtitle"><!-- 그룹 소개 문구(비워둠) --></div>
        </div>
        <div class="right">
          <!-- 대표 이미지 자리: images/group.jpg 로 교체하세요 -->
          <div style="width:100%;border-radius:10px;overflow:hidden;height:220px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));display:flex;align-items:center;justify-content:center">
            <img src="images/group.jpg" alt="NewBit 대표 이미지" style="width:100%;height:100%;object-fit:cover;display:block" onerror="this.style.filter='grayscale(60%)';this.style.opacity='0.6'">
          </div>
        </div>
      </section>

      <!-- 멤버 카드(메인) -->
      <section style="margin-top:22px">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:12px">
          <h3 style="margin:0">멤버</h3>
          <div style="color:var(--muted);font-size:13px">클릭하면 아래 상세로 이동</div>
        </div>

        <div class="members-grid" id="members">
          <!-- 각 카드에 들어갈 이미지는 images/seoha.jpg, images/ondo.jpg 등으로 교체하세요 -->
          <div class="member-card" data-target="m-seoha">
            <div class="avatar">
              <img src="images/seoha.jpg" alt="서하" onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22600%22 height=%22600%22><rect width=%22600%22 height=%22600%22 fill=%22%230b0b0b%22/><text x=%2230%25%22 y=%2255%25%22 fill=%22%23aaa%22 font-size=%2240%22 font-family=%22sans-serif%22>서하 이미지</text></svg>'">
            </div>
            <div class="member-name">서하</div>
            <div class="member-role"><!-- 역할(비워둠) --></div>
          </div>

          <div class="member-card" data-target="m-ondo">
            <div class="avatar">
              <img src="images/ondo.jpg" alt="온도" onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22600%22 height=%22600%22><rect width=%22600%22 height=%22600%22 fill=%22%230b0b0b%22/><text x=%2230%25%22 y=%2255%25%22 fill=%22%23aaa%22 font-size=%2240%22 font-family=%22sans-serif%22>온도 이미지</text></svg>'">
            </div>
            <div class="member-name">온도</div>
            <div class="member-role"></div>
          </div>

          <div class="member-card" data-target="m-yeongha">
            <div class="avatar">
              <img src="images/yeongha.jpg" alt="영하" onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22600%22 height=%22600%22><rect width=%22600%22 height=%22600%22 fill=%22%230b0b0b%22/><text x=%2230%25%22 y=%2255%25%22 fill=%22%23aaa%22 font-size=%2240%22 font-family=%22sans-serif%22>영하 이미지</text></svg>'">
            </div>
            <div class="member-name">영하</div>
            <div class="member-role"></div>
          </div>

          <div class="member-card" data-target="m-eun">
            <div class="avatar">
              <img src="images/eun.jpg" alt="은" onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22600%22 height=%22600%22><rect width=%22600%22 height=%22600%22 fill=%22%230b0b0b%22/><text x=%2230%25%22 y=%2255%25%22 fill=%22%23aaa%22 font-size=%2240%22 font-family=%22sans-serif%22>은 이미지</text></svg>'">
            </div>
            <div class="member-name">은</div>
            <div class="member-role"></div>
          </div>

          <div class="member-card" data-target="m-shinwoo">
            <div class="avatar">
              <img src="images/shinwoo.jpg" alt="신우" onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22600%22 height=%22600%22><rect width=%22600%22 height=%22600%22 fill=%22%230b0b0b%22/><text x=%2230%25%22 y=%2255%25%22 fill=%22%23aaa%22 font-size=%2240%22 font-family=%22sans-serif%22>신우 이미지</text></svg>'">
            </div>
            <div class="member-name">신우</div>
            <div class="member-role"></div>
          </div>
        </div>
      </section>

      <!-- 상세 섹션 (비어있는 내용 영역, 나중에 채우기 쉬움) -->
      <section class="details" id="member-details">
        <article class="detail" id="m-seoha">
          <div class="detail-left">
            <div class="big-img">
              <img src="images/seoha-big.jpg" alt="서하 상세 이미지" onerror="this.style.opacity=0.55">
            </div>
          </div>
          <div class="detail-right">
            <div class="title">
              <h2>서하</h2>
              <div style="color:var(--muted);font-size:13px"><!-- 직책/나이 등 --></div>
            </div>
            <div class="meta"><!-- 한 줄 소개(비워둠) --></div>
            <div class="content"><!-- 상세 소개(비워둠) --></div>
          </div>
        </article>

        <article class="detail" id="m-ondo">
          <div class="detail-left">
            <div class="big-img">
              <img src="images/ondo-big.jpg" alt="온도 상세 이미지" onerror="this.style.opacity=0.55">
            </div>
          </div>
          <div class="detail-right">
            <div class="title">
              <h2>온도</h2>
              <div style="color:var(--muted);font-size:13px"></div>
            </div>
            <div class="meta"></div>
            <div class="content"></div>
          </div>
        </article>

        <article class="detail" id="m-yeongha">
          <div class="detail-left">
            <div class="big-img">
              <img src="images/yeongha-big.jpg" alt="영하 상세 이미지" onerror="this.style.opacity=0.55">
            </div>
          </div>
          <div class="detail-right">
            <div class="title">
              <h2>영하</h2>
              <div style="color:var(--muted);font-size:13px"></div>
            </div>
            <div class="meta"></div>
            <div class="content"></div>
          </div>
        </article>

        <article class="detail" id="m-eun">
          <div class="detail-left">
            <div class="big-img">
              <img src="images/eun-big.jpg" alt="은 상세 이미지" onerror="this.style.opacity=0.55">
            </div>
          </div>
          <div class="detail-right">
            <div class="title">
              <h2>은</h2>
              <div style="color:var(--muted);font-size:13px"></div>
            </div>
            <div class="meta"></div>
            <div class="content"></div>
          </div>
        </article>

        <article class="detail" id="m-shinwoo">
          <div class="detail-left">
            <div class="big-img">
              <img src="images/shinwoo-big.jpg" alt="신우 상세 이미지" onerror="this.style.opacity=0.55">
            </div>
          </div>
          <div class="detail-right">
            <div class="title">
              <h2>신우</h2>
              <div style="color:var(--muted);font-size:13px"></div>
            </div>
            <div class="meta"></div>
            <div class="content"></div>
          </div>
        </article>
      </section>

      <footer>
        <!-- footer 비움 -->
      </footer>
    </main>
  </div>

  <script>
    // 카드 클릭 시 상세 섹션으로 부드럽게 스크롤
    document.querySelectorAll('.member-card').forEach(card=>{
      card.addEventListener('click', ()=>{
        const targetId = card.getAttribute('data-target');
        const el = document.getElementById(targetId);
        if(el){
          el.scrollIntoView({behavior:'smooth', block:'start'});
          // 짧게 강조 효과
          el.style.transition = 'box-shadow 0.4s ease';
          el.style.boxShadow = '0 18px 40px rgba(47,140,255,0.06)';
          setTimeout(()=> el.style.boxShadow = 'none', 700);
        }
      });
    });

    // 이미지가 없는 경우 시각적 표시(이미지는 images/ 폴더에 넣으세요)
    // 권장 파일명:
    // - images/group.jpg
    // - images/seoha.jpg, images/seoha-big.jpg
    // - images/ondo.jpg, images/ondo-big.jpg
    // - images/yeongha.jpg, images/yeongha-big.jpg
    // - images/eun.jpg, images/eun-big.jpg
    // - images/shinwoo.jpg, images/shinwoo-big.jpg

    // 키보드로 섹션 이동 (숫자 1~5)
    window.addEventListener('keydown', (e) => {
      if(e.key >= '1' && e.key <= '5'){
        const idx = Number(e.key);
        const ids = ['m-seoha','m-ondo','m-yeongha','m-eun','m-shinwoo'];
        const el = document.getElementById(ids[idx-1]);
        if(el) el.scrollIntoView({behavior:'smooth', block:'start'});
      }
    });

    // Prevent accidental text selection while dragging images
    document.addEventListener('dragstart', (e) => { if(e.target.tagName === 'IMG') e.preventDefault(); });
  </script>
</body>
</html>
