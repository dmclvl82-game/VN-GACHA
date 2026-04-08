<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VN Football Tycoon - Full Squad & Tactics</title>
    <style>
        :root {
            --grass-1: #2e7d32; --grass-2: #388e3c;
            --gold: #ffd700; --danger: #ff4757; --success: #2ecc71;
            --dark: #0f0f0f; --card-bg: #1e1e1e;
        }

        body {
            background: var(--dark); color: white;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0; display: flex; flex-direction: column; align-items: center;
            padding-bottom: 100px; overflow-x: hidden;
        }

        /* --- Header & Stats --- */
        .header {
            background: #1a1a1a; width: 100%; padding: 15px 0;
            text-align: center; border-bottom: 3px solid var(--gold);
            position: sticky; top: 0; z-index: 1000; box-shadow: 0 4px 20px rgba(0,0,0,0.5);
        }
        .stats-group { display: flex; justify-content: center; gap: 15px; margin-bottom: 15px; font-weight: bold; flex-wrap: wrap; }
        .stat-item { background: #333; padding: 6px 15px; border-radius: 20px; border: 1px solid var(--gold); font-size: 14px; }
        .action-group { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; }

        /* --- Sân Bóng --- */
        .pitch {
            width: 95%; max-width: 850px; height: 580px;
            background: repeating-linear-gradient(180deg, var(--grass-1), var(--grass-1) 50px, var(--grass-2) 50px, var(--grass-2) 100px);
            border: 5px solid rgba(255,255,255,0.4); border-radius: 15px;
            position: relative; margin: 20px 0; box-shadow: 0 20px 50px rgba(0,0,0,0.8);
            overflow: hidden;
        }
        .pitch::before {
            content: ''; position: absolute; top: 50%; left: 0; right: 0;
            height: 2px; background: rgba(255,255,255,0.3);
        }
        .center-circle {
            position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
            width: 120px; height: 120px; border: 2px solid rgba(255,255,255,0.3); border-radius: 50%;
        }

        .slot {
            position: absolute; width: 80px; height: 110px;
            transform: translate(-50%, -50%); display: flex; flex-direction: column;
            align-items: center; cursor: pointer; transition: 0.3s;
        }
        .slot:hover { transform: translate(-50%, -55%) scale(1.05); }
        .player-img { width: 70px; height: 85px; border-radius: 5px; border: 2px solid var(--gold); object-fit: cover; background: #000; box-shadow: 0 4px 10px rgba(0,0,0,0.5); }
        .player-name {
            width: 100%; font-size: 10px; font-weight: bold; text-align: center;
            background: rgba(0,0,0,0.85); color: var(--gold); padding: 3px 0;
            border-radius: 4px; margin-top: 3px; border: 1px solid var(--gold);
            white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
        }

        /* --- UI Grids & Gacha --- */
        .gacha-container { display: grid; grid-template-columns: repeat(auto-fill, minmax(120px, 1fr)); gap: 15px; width: 100%; padding: 10px; }
        .card-3d { width: 120px; height: 170px; perspective: 1000px; cursor: pointer; }
        .card-inner { position: relative; width: 100%; height: 100%; transition: transform 0.6s; transform-style: preserve-3d; }
        .card-3d.flipped .card-inner { transform: rotateY(180deg); }
        .card-face { position: absolute; width: 100%; height: 100%; backface-visibility: hidden; border-radius: 10px; border: 2px solid var(--gold); box-shadow: 0 5px 15px rgba(0,0,0,0.5); }
        .card-back { background: linear-gradient(45deg, #111, #333); display: flex; align-items: center; justify-content: center; font-size: 24px; color: var(--gold); font-weight: bold; letter-spacing: 2px; }
        .card-front { background: #222; transform: rotateY(180deg); padding: 8px; display: flex; flex-direction: column; align-items: center; box-sizing: border-box; }
        .card-front img { width: 100%; height: 100px; object-fit: cover; border-radius: 5px; margin-bottom: 5px; }
        .card-front.selected { border: 4px solid var(--success); box-shadow: 0 0 20px var(--success); }

        .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(130px, 1fr)); gap: 15px; width: 95%; max-width: 1000px; margin: 10px auto 30px; }
        .item-card { background: var(--card-bg); padding: 10px; border-radius: 8px; border: 1px solid #444; text-align: center; transition: 0.2s; }
        .item-card:hover { border-color: var(--gold); transform: translateY(-3px); }
        .item-card img { width: 100%; height: 120px; object-fit: cover; border-radius: 5px; margin-bottom: 8px; }

        .btn { padding: 8px 15px; border: none; border-radius: 5px; font-weight: bold; cursor: pointer; text-transform: uppercase; transition: 0.2s; }
        .btn:hover { filter: brightness(1.1); }
        .btn-gacha { background: #f39c12; color: white; }
        .btn-danger { background: var(--danger); color: white; }
        .btn-clear { background: #c0392b; color: white; }

        #gacha-screen {
            display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.98);
            z-index: 5000; flex-direction: column; align-items: center; padding: 20px; overflow-y: auto;
        }

        .modal {
            display: none; position: fixed; 
            background: rgba(25,25,25,0.98); border: 2px solid var(--gold); padding: 15px;
            z-index: 4000; width: 320px; border-radius: 12px; box-shadow: 0 10px 40px rgba(0,0,0,0.9);
            transition: opacity 0.2s;
        }

        .section-title { color: var(--gold); width: 95%; max-width: 1000px; margin: 20px 0 10px; border-left: 5px solid var(--gold); padding-left: 10px; text-transform: uppercase; }
        
        .list-item-row { display: flex; align-items: center; gap: 15px; background: #222; padding: 8px; border-radius: 8px; margin-bottom: 8px; border: 1px solid #444; cursor: pointer; transition: 0.2s; }
        .list-item-row:hover { border-color: var(--gold); background: #333; }
    </style>
</head>
<body>

<div class="header">
    <h2 style="margin:0 0 15px 0; color:var(--gold); letter-spacing: 1px;">VN FOOTBALL TYCOON - FULL VERSION</h2>
    <div class="stats-group">
        <div class="stat-item">💰 <span id="money">5,000</span> VNĐ</div>
        <div class="stat-item">📦 KHO: <span id="inv-size">0</span></div>
        <div class="stat-item" id="off-box">⚠️ TRÁI SỞ TRƯỜNG: <span id="off-count">0</span>/5</div>
    </div>
    <div class="action-group">
        <button class="btn btn-gacha" onclick="startGacha()">🎁 GACHA 11 LẤY 5 (500 VNĐ)</button>
        <button class="btn btn-clear" onclick="clearPitch()">🧹 THU HỒI</button>
        <select id="formation-select" onchange="setFormation(this.value)" style="padding: 8px 12px; border-radius: 5px; background: #333; color: var(--gold); border: 1px solid var(--gold); font-weight: bold; cursor: pointer;">
            <option value="4-3-3">4-3-3 (Biên)</option>
            <option value="4-4-2">4-4-2 (Cổ điển)</option>
            <option value="3-5-2">3-5-2 (Trung lộ)</option>
            <option value="5-3-2">5-3-2 (Phòng ngự)</option>
            <option value="5-4-1">5-4-1 (Đổ bê tông)</option>
            <option value="4-2-3-1">4-2-3-1 (Hiện đại)</option>
        </select>
    </div>
</div>

<div class="pitch" id="pitch"><div class="center-circle"></div></div>

<h3 class="section-title">📦 KHO CẦU THỦ</h3>
<div id="inventory-grid" class="grid"></div>

<h3 class="section-title">🏪 THỊ TRƯỜNG CHUYỂN NHƯỢNG (43 CẦU THỦ)</h3>
<div id="market-grid" class="grid"></div>

<div id="gacha-screen">
    <h2 style="color: var(--gold); font-size: 28px; margin-bottom: 5px;">LẬT THẺ MAY MẮN</h2>
    <p style="color: #ccc; margin-bottom: 20px;">Lật thẻ và chọn 5 cầu thủ. Cầu thủ không được chọn sẽ được tự động bán lại (50%)!</p>
    <div id="gacha-area" class="gacha-container" style="max-width: 900px;"></div>
    <div style="margin-top: 30px; height: 50px;">
        <button id="confirm-gacha" class="btn" style="background: var(--success); display: none; padding: 12px 30px; font-size: 16px;" onclick="finishGacha()">XÁC NHẬN CHỌN (5/5)</button>
    </div>
</div>

<div id="select-modal" class="modal">
    <h3 id="modal-title" style="margin-top:0; margin-bottom: 5px; color: var(--gold); text-align: center; font-size:16px;"></h3>
    <p id="modal-subtitle" style="text-align: center; color: #aaa; font-size: 11px; margin-top: 0; margin-bottom: 10px;"></p>
    <div id="modal-list" style="max-height: 280px; overflow-y: auto; padding-right: 5px;"></div>
    <button class="btn" style="width:100%; margin-top:10px; background:#444; color:white; padding: 8px;" onclick="closeModal()">ĐÓNG QUẢN LÝ</button>
</div>

<script>
// --- DATABASE (ĐỦ 43 CẦU THỦ) ---
const playersDB = [
    {n: "Lê Công Vinh", r: ["FW"], p: 5000, img: "https://images2.thanhnien.vn/528068263637045248/2024/11/11/00-cong-vinh-afc-1731314382874573488114.jpg"}, 
    {n: "Lê Huỳnh Đức", r: ["FW"], p: 4900, img: "https://static.tuoitre.vn/tto/i/s626//2015/08/15/197500d4.jpg"}, 
    {n: "Phạm Văn Quyến", r: ["FW"], p: 4800, img: "https://danviet.ex-cdn.com/files/f1/2020/8/17/vanquyenandkorea-1597639433784-15976394337852138929871.jpg"},
    {n: "Nguyễn Anh Đức", r: ["FW"], p: 4300, img: "https://media-cdn-v2.laodong.vn/storage/newsportal/2018/12/4/644808/Anhduc-01-Bb-Baaabjt.jpg"}, 
    {n: "Nguyễn Tiến Linh", r: ["FW"], p: 4200, img: "https://hnm.1cdn.vn/2021/10/17/hanoimoi.com.vn-uploads-images-phananh-2021-10-17-_tien-linh-1.jpg"}, 
    {n: "Nguyễn Văn Quyết", r: ["FW", "MF"], p: 4500, img: "https://vff.org.vn/uploads/images/q.jpg"},
    {n: "Công Phượng", r: ["FW"], p: 4000, img: "https://kenh14cdn.com/203336854389633024/2025/1/22/6246571422759378059923664650795586897838080n-1737460529335860990721-1737506605493-17375066057272098326553.jpg"},
    {n: "Văn Toàn", r: ["FW"], p: 3800, img: "https://wikasports.com/wp-content/uploads/2022/06/nguyen-van-toan-1-min.jpg"},
    {n: "Huỳnh Kesley", r: ["FW"], p: 4100, img: "https://i.ex-cdn.com/nongnghiepmoitruong.vn/files/f1/Image/2010/1/12/al.jpg"},
    {n: "Đỗ Merlo", r: ["FW"], p: 4100, img: "https://thethaovanhoa.mediacdn.vn/372676912336973824/2024/5/10/do-merlo-1715354755304717673567.jpg"}, 
    {n: "Samson", r: ["FW"], p: 4200, img: "https://media-cdn-v2.laodong.vn/Storage/NewsPortal/2021/10/19/965140/Samson-2.jpg"}, 
    {n: "Nguyễn Xuân Son", r: ["FW"], p: 4900, img: "https://cafefcdn.com/203337114487263232/2025/1/3/xuan-son-10-1735733848-1735834255664853711911-1735887909604-1735887909770447409970.jpg"},
    {n: "Nguyễn Đình Bắc", r: ["FW"], p: 2500, img: "https://hnm.1cdn.vn/2026/02/24/b8778693c4/24-dinh-bac.jpeg"},
    {n: "Nguyễn Hồng Sơn", r: ["MF"], p: 5000, img: "https://thethaovanhoa.mediacdn.vn/372676912336973824/2023/5/24/hong-son-1-16849606313161167413318.jpg"},
    {n: "Minh Phương", r: ["MF"], p: 4500, img: "https://cdn.bongdaplus.vn/Assets/Media/2021/12/05/26/minh-phuong.jpg"},
    {n: "Thành Lương", r: ["MF", "FW"], p: 4600, img: "https://images2.thanhnien.vn/thumb_w/686/528068263637045248/2023/9/6/thanhluongngay912lbqa-1693985417702858921814-0-56-960-776-crop-16939855771151559164412.jpg"},
    {n: "Nguyễn Quang Hải", r: ["MF", "FW"], p: 4800, img: "https://sovhtt.hanoi.gov.vn/wp-content/uploads/2021/08/qh3821-512x600.jpg"},
    {n: "Đỗ Hùng Dũng", r: ["MF"], p: 4200, img: "https://nld.mediacdn.vn/291774122806476800/2021/11/26/do-hung-dung-nguoi-3-phoi-cua-hlv-park-hang-seo-doi-hinh-tieu-bieu-vong-1-8-asian-cup-2019-8-1571210071-width500height334-16379133462541344561971.jpg"},
    {n: "Hoàng Đức", r: ["MF", "FW"], p: 4700, img: "https://photo.znews.vn/w660/Uploaded/ofh_btgazspf/2025_01_07/472480850_2055491131619613_3263688441424663616_n.jpg"},
    {n: "Võ Hoàng Bửu", r: ["MF"], p: 4100, img: "https://sohanews.sohacdn.com/2016/3-1475566980072.jpg"}, 
    {n: "Lê Tấn Tài", r: ["MF"], p: 4000, img: "https://upload.wikimedia.org/wikipedia/commons/e/e0/Le_Tan_Tai.jpg"}, 
    {n: "Tuấn Anh", r: ["MF"], p: 3800, img: "https://wikasports.com/wp-content/uploads/2022/06/cau-thu-nguyen-tuan-anh-min.jpg"},
    {n: "Phan Văn Đức", r: ["MF", "FW"], p: 3600, img: "https://cdn2.tuoitre.vn/thumb_w/480/471584752817336320/2024/3/31/phan-van-duc-thanh-hoa-cong-an-ha-noi-v-league-2023-2024-17118909093131615012001.jpg"}, 
    {n: "Lee Nguyễn", r: ["MF", "FW"], p: 4400, img: "https://media-cdn-v2.laodong.vn/Storage/NewsPortal/2020/2/18/785259/Lee-Nguyen.jpg"}, 
    {n: "Đỗ Hoàng Hên", r: ["MF"], p: 3000, img: "https://media.vov.vn/sites/default/files/styles/large/public/2026-03/do_hoang_hen_0.jpg"}, 
    {n: "Khuất Văn Khang", r: ["MF", "DF", "FW"], p: 3200, img: "https://cdn.tuoitre.vn/thumb_w/640/471584752817336320/2023/4/9/bibu-1681029021220679202776.jpg"},
    {n: "Vũ Như Thành", r: ["DF"], p: 4400, img: "https://bna.1cdn.vn/2011/11/28/uploaded-dataimages-201305-original-_770570_small_68574.jpg"}, 
    {n: "Quế Ngọc Hải", r: ["DF"], p: 4000, img: "https://cdn.24h.com.vn/upload/4-2024/images/2024-12-04/1733301873-que-ngoc-hai-cau-thu-so-huu-khoi-tai-san-khung-ca-nha-va-xe-hon-nhan-vien-man-tu-ngay-cuoi-vo-hoa-kh-new-project-4-4696-157-width660height550.jpg"}, 
    {n: "Đỗ Khải", r: ["DF"], p: 4300, img: "https://thanhnien.mediacdn.vn/uploaded/quangtuyen/2020_04_16/dokhai03_UVBA.jpg?width=500"},
    {n: "Tam Lang", r: ["DF"], p: 5000, img: "https://nld.mediacdn.vn/thumb_w/698/2014/hlv%20Pham%20Huynh%20Tam%20Lang-05d1b.jpg"},
    {n: "Hữu Thắng", r: ["DF"], p: 4200, img: "https://static.tuoitre.vn/tto/i/s626/2003/12/16/1bKh6fru.jpg"}, 
    {n: "Huy Hoàng", r: ["DF"], p: 3900, img: "https://hoangvietauto.vn/wp-content/uploads/HLV-Nguyen-Huy-Hoang-la-ai-1-thang-kiem-duoc-bao-nhieu-Co-ban-do-khong-4.jpg"},
    {n: "Văn Hậu", r: ["DF", "MF"], p: 3800, img: "https://s1.media.ngoisao.vn/resize_580/news/2021/08/24/doan-van-hau-ngoisaovn-w660-h885.jpg"},
    {n: "Bùi Tiến Dũng", r: ["DF"], p: 3000, img: "https://media.thuonghieucongluan.vn/uploads/2019_02_04/trung-ve-bui-tien-dung-1549267602.jpg"}, 
    {n: "Duy Mạnh", r: ["DF"], p: 3200, img: "https://vff.org.vn/wp-content/uploads/2024/03/Duy-manh-2024.jpg"}, 
    {n: "Ngọc Duy", r: ["DF"], p: 2800, img: "https://cdnmedia.webthethao.vn/uploads/media/12_7/unnamed.jpg"},
    {n: "Đình Trọng", r: ["DF"], p: 3500, img: "https://media-cdn-v2.laodong.vn/Storage/NewsPortal/2022/2/12/1013680/IMG_1519.JPG"}, 
    {n: "Cao Pendant", r: ["DF"], p: 3100, img: "https://images2.thanhnien.vn/528068263637045248/2025/3/19/img3461-1742381290210260796310.jpeg"},
    {n: "Phạm Văn Rạng", r: ["GK"], p: 5000, img: "https://cdn-img.thethao247.vn/origin_640x0/upload/hungtm/2020/11/26/huyen-thoai-bong-da-viet-nam-pham-van-rang-155323-1.png"}, 
    {n: "Dương Hồng Sơn", r: ["GK"], p: 4500, img: "https://baokhanhhoa.vn/file/e7837c02857c8ca30185a8c39b582c03/dataimages/201001/original/images298421_hong-son.jpg"}, 
    {n: "Đặng Văn Lâm", r: ["GK"], p: 3500, img: "https://cafefcdn.com/203337114487263232/2022/5/29/photo-1-16537979247882075743387.jpg"},
    {n: "Nguyễn Filip", r: ["GK"], p: 3800, img: "https://cdn2.tuoitre.vn/thumb_w/480/471584752817336320/2023/12/7/filip-nguyen-1701925420569556565170.jpg"}, 
    {n: "Võ Văn Hạnh", r: ["GK"], p: 3000, img: "https://bna.1cdn.vn/2020/05/02/uploaded-trungkienbna-2020_05_02-_tuyenvntapsanthongnhat_ngay66_sang_anhkhahoa49_curg6903448_252020.jpg"}
];

// --- 6 SƠ ĐỒ CHIẾN THUẬT ---
const formationData = {
    "4-3-3": [{r:'GK',t:90,l:50},{r:'DF',t:70,l:15},{r:'DF',t:75,l:35},{r:'DF',t:75,l:65},{r:'DF',t:70,l:85},{r:'MF',t:45,l:50},{r:'MF',t:40,l:25},{r:'MF',t:40,l:75},{r:'FW',t:15,l:15},{r:'FW',t:12,l:50},{r:'FW',t:15,l:85}],
    "4-4-2": [{r:'GK',t:90,l:50},{r:'DF',t:72,l:15},{r:'DF',t:76,l:35},{r:'DF',t:76,l:65},{r:'DF',t:72,l:85},{r:'MF',t:45,l:15},{r:'MF',t:48,l:38},{r:'MF',t:48,l:62},{r:'MF',t:45,l:85},{r:'FW',t:18,l:35},{r:'FW',t:18,l:65}],
    "3-5-2": [{r:'GK',t:90,l:50},{r:'DF',t:75,l:20},{r:'DF',t:78,l:50},{r:'DF',t:75,l:80},{r:'MF',t:50,l:50},{r:'MF',t:40,l:15},{r:'MF',t:35,l:35},{r:'MF',t:35,l:65},{r:'MF',t:40,l:85},{r:'FW',t:15,l:35},{r:'FW',t:15,l:65}],
    "5-3-2": [{r:'GK',t:90,l:50},{r:'DF',t:60,l:10},{r:'DF',t:72,l:30},{r:'DF',t:78,l:50},{r:'DF',t:72,l:70},{r:'DF',t:60,l:90},{r:'MF',t:42,l:25},{r:'MF',t:45,l:50},{r:'MF',t:42,l:75},{r:'FW',t:15,l:35},{r:'FW',t:15,l:65}],
    "5-4-1": [{r:'GK',t:90,l:50},{r:'DF',t:60,l:10},{r:'DF',t:72,l:30},{r:'DF',t:78,l:50},{r:'DF',t:72,l:70},{r:'DF',t:60,l:90},{r:'MF',t:42,l:20},{r:'MF',t:45,l:40},{r:'MF',t:45,l:60},{r:'MF',t:42,l:80},{r:'FW',t:15,l:50}],
    "4-2-3-1": [{r:'GK',t:90,l:50},{r:'DF',t:70,l:15},{r:'DF',t:75,l:35},{r:'DF',t:75,l:65},{r:'DF',t:70,l:85},{r:'MF',t:52,l:35},{r:'MF',t:52,l:65},{r:'MF',t:32,l:15},{r:'MF',t:28,l:50},{r:'MF',t:32,l:85},{r:'FW',t:10,l:50}]
};

const placeholderImg = "https://via.placeholder.com/75x95/333/gold?text=No+Image";

let money = 5000, inventory = [], lineup = Array(11).fill(null), activeFormation = "4-3-3";
let gachaTemp = [], gachaSelected = [];

function getOffPosCount() {
    return lineup.reduce((acc, p, i) => (p && !p.r.includes(formationData[activeFormation][i].r)) ? acc + 1 : acc, 0);
}

function startGacha() {
    if (money < 500) return alert("Bạn không đủ 500 VNĐ để quay Gacha!");
    money -= 500; gachaTemp = []; gachaSelected = [];
    for (let i = 0; i < 11; i++) gachaTemp.push(playersDB[Math.floor(Math.random() * playersDB.length)]);
    
    document.getElementById('gacha-screen').style.display = 'flex';
    const area = document.getElementById('gacha-area'); area.innerHTML = '';
    document.getElementById('confirm-gacha').style.display = 'none';

    gachaTemp.forEach((p, i) => {
        const wrap = document.createElement('div'); wrap.className = 'card-3d';
        wrap.innerHTML = `<div class="card-inner" data-index="${i}">
            <div class="card-face card-back">VFF</div>
            <div class="card-face card-front">
                <img src="${p.img}" onerror="this.src='${placeholderImg}'">
                <b style="font-size:11px; margin-top:5px; text-align:center;">${p.n}</b>
                <small style="color:var(--gold)">${p.r.join('/')}</small>
            </div></div>`;
        wrap.onclick = () => {
            const front = wrap.querySelector('.card-front');
            if (!wrap.classList.contains('flipped')) wrap.classList.add('flipped');
            else {
                if (gachaSelected.includes(i)) { gachaSelected = gachaSelected.filter(x => x !== i); front.classList.remove('selected'); } 
                else if (gachaSelected.length < 5) { gachaSelected.push(i); front.classList.add('selected'); }
                document.getElementById('confirm-gacha').style.display = (gachaSelected.length === 5) ? 'block' : 'none';
            }
        };
        area.appendChild(wrap);
    });
    updateUI();
}

function finishGacha() {
    let soldBonus = 0;
    gachaTemp.forEach((p, i) => {
        if (gachaSelected.includes(i)) {
             if(!inventory.find(x => x.n === p.n)) inventory.push(p);
             else soldBonus += Math.floor(p.p * 0.5); // Trùng thì bán luôn
        } else {
             soldBonus += Math.floor(p.p * 0.5); // Không chọn thì bán
        }
    });
    money += soldBonus;
    document.getElementById('gacha-screen').style.display = 'none';
    if(soldBonus > 0) alert(`Thu về ${soldBonus.toLocaleString()} VNĐ từ các thẻ không giữ lại!`);
    save(); renderAll();
}

function renderMarket() {
    const area = document.getElementById('market-grid'); area.innerHTML = '';
    [...playersDB].sort((a,b) => b.p - a.p).forEach(p => {
        const isOwned = inventory.find(x => x.n === p.n);
        area.innerHTML += `<div class="item-card"><img src="${p.img}" onerror="this.src='${placeholderImg}'">
            <div style="font-size:12px; font-weight:bold; height:30px;">${p.n}</div>
            <div style="font-size:11px; color:#aaa; margin-bottom:5px;">Gốc: ${p.r.join('/')}</div>
            <div style="color:var(--gold); font-weight:bold; margin-bottom:10px;">${p.p.toLocaleString()} VNĐ</div>
            <button class="btn" style="width:100%; background:${isOwned?'#555':'#3498db'}; color:white; cursor:${isOwned?'not-allowed':'pointer'}" 
            ${isOwned ? 'disabled' : ''} onclick="buyPlayer('${p.n}')">${isOwned ? 'ĐÃ SỞ HỮU' : 'MUA NGAY'}</button></div>`;
    });
}

function buyPlayer(name) {
    const p = playersDB.find(x => x.n === name);
    if (money < p.p) return alert("Không đủ tiền!");
    money -= p.p; inventory.push(p); save(); renderAll();
}

function renderInventory() {
    const area = document.getElementById('inventory-grid'); area.innerHTML = '';
    if(inventory.length === 0) return area.innerHTML = `<p style="grid-column: 1/-1; text-align:center; color:#888;">Kho trống!</p>`;
    
    [...inventory].sort((a,b) => a.n.localeCompare(b.n)).forEach((p) => {
        const isOnPitch = lineup.findIndex(x => x && x.n === p.n) !== -1;
        area.innerHTML += `<div class="item-card" style="${isOnPitch?'border-color:var(--success)':''}"><img src="${p.img}" onerror="this.src='${placeholderImg}'">
            <div style="font-size:12px; font-weight:bold;">${p.n}</div><div style="font-size:11px; color:#aaa; margin-bottom:5px;">${p.r.join('/')}</div>
            ${isOnPitch ? `<div style="background:var(--success); color:white; font-size:11px; padding:4px; border-radius:4px; font-weight:bold; margin-top:10px;">ĐANG TRÊN SÂN</div>` 
            : `<button class="btn btn-danger" style="width:100%; padding:5px; font-size:11px; margin-top:5px;" onclick="sellPlayer(\`${p.n}\`)">BÁN (${Math.floor(p.p*0.5).toLocaleString()})</button>`}</div>`;
    });
}

function sellPlayer(name) {
    const pData = playersDB.find(x => x.n === name);
    if(!confirm(`Bán ${name} với giá ${Math.floor(pData.p * 0.5).toLocaleString()} VNĐ?`)) return;
    const idx = inventory.findIndex(x => x.n === name);
    if (idx !== -1) {
        money += Math.floor(inventory[idx].p * 0.5);
        inventory.splice(idx, 1);
        lineup = lineup.map(p => (p && p.n === name) ? null : p);
        save(); renderAll();
    }
}

function renderPitch() {
    const p = document.getElementById('pitch');
    p.querySelectorAll('.slot').forEach(el => el.remove());

    formationData[activeFormation].forEach((pos, i) => {
        const slot = document.createElement('div');
        slot.className = 'slot'; slot.style.top = pos.t + '%'; slot.style.left = pos.l + '%'; slot.style.zIndex = pos.r === 'GK' ? "100" : "10";
        const player = lineup[i];
        
        if (player) {
            const isOff = !player.r.includes(pos.r);
            slot.innerHTML = `<img src="${player.img}" onerror="this.src='${placeholderImg}'" class="player-img" style="${isOff ? 'border-color:var(--danger)' : ''}">
                <div class="player-name" style="${isOff ? 'background:var(--danger); color:white;' : ''}">${player.n} ${isOff ? '⚠️' : ''}</div>`;
        } else {
            slot.innerHTML = `<div style="width:40px; height:40px; border:2px dashed rgba(255,255,255,0.5); border-radius:50%; display:flex; align-items:center; justify-content:center; color:rgba(255,255,255,0.5); font-size:20px; transition:0.3s; background:rgba(0,0,0,0.3)">+</div>
                <div class="player-name" style="background:rgba(0,0,0,0.5); border-color:#555;">${pos.r}</div>`;
        }
        slot.onclick = (e) => openPicker(i, pos.r, e);
        p.appendChild(slot);
    });
    updateUI();
}

function openPicker(idx, roleReq, e) {
    const modal = document.getElementById('select-modal');
    const list = document.getElementById('modal-list');
    const curOff = getOffPosCount();
    const isCurrentOff = lineup[idx] && !lineup[idx].r.includes(roleReq);
    const effectiveOff = isCurrentOff ? curOff - 1 : curOff; 

    document.getElementById('modal-title').innerText = "CHỌN CẦU THỦ (" + roleReq + ")";
    document.getElementById('modal-subtitle').innerText = `Lỗi vị trí: ${curOff}/5`;
    list.innerHTML = ''; modal.style.display = 'block';

    if (e && window.innerWidth > 600) { 
        const slotRect = e.currentTarget.getBoundingClientRect();
        const modalRect = modal.getBoundingClientRect();
        let topPos = slotRect.top; 
        let leftPos = slotRect.right + 15;
        if (leftPos + modalRect.width > window.innerWidth) leftPos = slotRect.left - modalRect.width - 15;
        if (topPos + modalRect.height > window.innerHeight) topPos = window.innerHeight - modalRect.height - 20;
        modal.style.top = topPos + 'px'; modal.style.left = leftPos + 'px'; modal.style.transform = 'none';
    } else {
        modal.style.top = '35%'; modal.style.left = '50%'; modal.style.transform = 'translate(-50%, -50%)';
    }

    if (lineup[idx]) {
        list.innerHTML += `<div class="list-item-row" style="justify-content:center; border-color:var(--danger);" onclick="removePlayer(${idx})">
            <b style="color:var(--danger)">❌ THÁO CẦU THỦ</b></div>`;
    }

    const available = inventory.filter(p => !lineup.some((s, si) => s && s.n === p.n && si !== idx));
    if(available.length === 0) return list.innerHTML += `<p style="text-align:center; color:#888;">Không có cầu thủ khả dụng.</p>`;

    available.forEach(p => {
        const isRightPos = p.r.includes(roleReq); const canPick = isRightPos || effectiveOff < 5;
        const row = document.createElement('div'); row.className = 'list-item-row';
        row.style.opacity = canPick ? '1' : '0.4'; row.style.cursor = canPick ? 'pointer' : 'not-allowed';
        row.innerHTML = `<img src="${p.img}" onerror="this.src='${placeholderImg}'" style="width:35px; height:45px; object-fit:cover; border-radius:4px; border:1px solid ${isRightPos?'var(--gold)':'#555'};">
            <div style="flex:1;"><div style="font-weight:bold; font-size:13px; color:${canPick?'white':'#888'};">${p.n}</div><div style="font-size:10px; color:#aaa;">Sở trường: ${p.r.join(', ')}</div></div>
            ${!isRightPos ? '<span style="color:var(--danger); font-size:10px; font-weight:bold; border:1px solid var(--danger); padding:2px; border-radius:3px;">TRÁI KÈO</span>' : ''}`;
        if(canPick) row.onclick = () => { lineup[idx] = p; closeModal(); renderPitch(); renderInventory(); save(); };
        list.appendChild(row);
    });
}

function removePlayer(idx) { lineup[idx] = null; closeModal(); renderPitch(); renderInventory(); save(); }
function clearPitch() { if(!confirm("Rút toàn bộ đội hình về kho?")) return; lineup = Array(11).fill(null); save(); renderPitch(); renderInventory(); }
function setFormation(v) { activeFormation = v; lineup = Array(11).fill(null); save(); renderPitch(); renderInventory(); }
function updateUI() { 
    document.getElementById('money').innerText = money.toLocaleString(); document.getElementById('inv-size').innerText = inventory.length;
    const off = getOffPosCount(); document.getElementById('off-count').innerText = off;
    document.getElementById('off-box').style.color = off >= 5 ? 'var(--danger)' : 'var(--gold)';
}
function closeModal() { document.getElementById('select-modal').style.display = 'none'; }
function renderAll() { renderInventory(); renderMarket(); renderPitch(); }
function save() { localStorage.setItem('VNF_ULTIMATE_SAVE', JSON.stringify({m: money, inv: inventory.map(p=>p.n), line: lineup.map(p=>p?p.n:null), form: activeFormation})); }
function load() {
    const s = localStorage.getItem('VNF_ULTIMATE_SAVE');
    if (s) { 
        const d = JSON.parse(s); money = d.m || 5000; 
        inventory = (d.inv || []).map(name => playersDB.find(p => p.n === name)).filter(x => x);
        lineup = (d.line || []).map(name => name ? playersDB.find(p => p.n === name) : null);
        activeFormation = d.form || "4-3-3"; document.getElementById('formation-select').value = activeFormation; 
    }
    renderAll();
}
window.onload = load;
</script>
</body>
</html>
