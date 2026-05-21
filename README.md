<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>محاكاة شحن المتسعة | الأستاذ سيف</title>

<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Cairo',sans-serif;
}

body{
    min-height:100vh;
    overflow:hidden;
    background:
    radial-gradient(circle at top,#16213e 0%,#0f172a 45%,#020617 100%);
    display:flex;
    justify-content:center;
    align-items:center;
    position:relative;
    color:white;
}

/* خلفية متحركة */

body::before{
    content:'';
    position:absolute;
    width:700px;
    height:700px;
    background:linear-gradient(#00e5ff,#0066ff);
    border-radius:50%;
    filter:blur(180px);
    opacity:.18;
    animation:float 8s ease-in-out infinite;
}

@keyframes float{
    0%,100%{transform:translateY(0)}
    50%{transform:translateY(-30px)}
}

.container{
    width:95%;
    max-width:1200px;
    background:rgba(255,255,255,.05);
    border:1px solid rgba(255,255,255,.08);
    backdrop-filter:blur(20px);
    border-radius:35px;
    padding:40px;
    box-shadow:
    0 0 40px rgba(0,0,0,.4),
    inset 0 0 20px rgba(255,255,255,.03);
    position:relative;
    z-index:2;
}

.header{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:40px;
    flex-wrap:wrap;
    gap:20px;
}

.logo{
    font-size:34px;
    font-weight:800;
    background:linear-gradient(90deg,#00e5ff,#4facfe,#ffffff);
    -webkit-background-clip:text;
    -webkit-text-fill-color:transparent;
}

.badges{
    display:flex;
    gap:15px;
    flex-wrap:wrap;
}

.badge{
    background:rgba(255,255,255,.08);
    border:1px solid rgba(255,255,255,.1);
    padding:12px 22px;
    border-radius:18px;
    font-size:15px;
    font-weight:700;
    backdrop-filter:blur(10px);
    box-shadow:0 8px 20px rgba(0,0,0,.25);
}

.grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:35px;
}

.card{
    background:rgba(255,255,255,.04);
    border:1px solid rgba(255,255,255,.08);
    border-radius:28px;
    padding:30px;
    position:relative;
    overflow:hidden;
}

.card::before{
    content:'';
    position:absolute;
    inset:0;
    background:linear-gradient(
        130deg,
        rgba(255,255,255,.05),
        transparent
    );
}

.title{
    font-size:26px;
    margin-bottom:25px;
    font-weight:800;
    color:#dbeafe;
}

.circuit{
    position:relative;
    height:320px;
    display:flex;
    align-items:center;
    justify-content:center;
}

.line{
    position:absolute;
    width:70%;
    height:6px;
    background:#00d9ff;
    border-radius:20px;
    box-shadow:0 0 20px #00d9ff;
}

.capacitor{
    position:absolute;
    display:flex;
    gap:22px;
}

.plate{
    width:16px;
    height:150px;
    border-radius:10px;
    background:linear-gradient(#ffffff,#00e5ff);
    box-shadow:0 0 30px #00e5ff;
    animation:pulse 1.5s infinite;
}

@keyframes pulse{
    0%,100%{
        opacity:.7;
        transform:scaleY(1);
    }
    50%{
        opacity:1;
        transform:scaleY(1.08);
    }
}

.energy{
    position:absolute;
    width:18px;
    height:18px;
    background:#00e5ff;
    border-radius:50%;
    box-shadow:0 0 20px #00e5ff;
    animation:move 3s linear infinite;
}

.energy:nth-child(1){animation-delay:0s;}
.energy:nth-child(2){animation-delay:1s;}
.energy:nth-child(3){animation-delay:2s;}

@keyframes move{
    0%{
        transform:translateX(-320px);
        opacity:0;
    }
    10%{opacity:1;}
    90%{opacity:1;}
    100%{
        transform:translateX(320px);
        opacity:0;
    }
}

.info{
    display:flex;
    flex-direction:column;
    gap:18px;
}

.info-box{
    background:rgba(255,255,255,.05);
    border:1px solid rgba(255,255,255,.08);
    padding:18px;
    border-radius:18px;
}

.info-box h3{
    margin-bottom:8px;
    color:#7dd3fc;
}

.progress{
    width:100%;
    height:18px;
    background:rgba(255,255,255,.08);
    border-radius:20px;
    overflow:hidden;
    margin-top:12px;
}

.bar{
    width:0%;
    height:100%;
    border-radius:20px;
    background:linear-gradient(90deg,#00e5ff,#0066ff);
    box-shadow:0 0 20px #00e5ff;
    animation:charge 6s infinite;
}

@keyframes charge{
    0%{width:0%;}
    50%{width:100%;}
    100%{width:0%;}
}

.footer{
    margin-top:35px;
    text-align:center;
    color:#cbd5e1;
    opacity:.9;
    font-size:15px;
}

@media(max-width:900px){

    .grid{
        grid-template-columns:1fr;
    }

    .container{
        padding:25px;
    }

    .logo{
        font-size:25px;
    }

}

</style>
</head>

<body>

<div class="container">

    <div class="header">

        <div class="logo">
            محاكاة شحن المتسعة الكهربائية
        </div>

        <div class="badges">

            <div class="badge">
                👨‍🏫 إعداد الأستاذ سيف الربيعي
            </div>

            <div class="badge">
                👨‍💻 إعداد الطالب ALI HAZIM
            </div>

        </div>

    </div>

    <div class="grid">

        <!-- المحاكاة -->

        <div class="card">

            <div class="title">
                ⚡ المحاكاة الفيزيائية
            </div>

            <div class="circuit">

                <div class="line"></div>

                <div class="capacitor">
                    <div class="plate"></div>
                    <div class="plate"></div>
                </div>

                <div class="energy"></div>
                <div class="energy"></div>
                <div class="energy"></div>

            </div>

        </div>

        <!-- المعلومات -->

        <div class="card">

            <div class="title">
                📊 بيانات الشحن
            </div>

            <div class="info">

                <div class="info-box">
                    <h3>الجهد الكهربائي</h3>
                    <p>12V DC</p>
                </div>

                <div class="info-box">
                    <h3>سعة المتسعة</h3>
                    <p>2200 µF</p>
                </div>

                <div class="info-box">
                    <h3>نسبة الشحن</h3>

                    <div class="progress">
                        <div class="bar"></div>
                    </div>

                </div>

                <div class="info-box">
                    <h3>الحالة</h3>
                    <p>Charging...</p>
                </div>

            </div>

        </div>

    </div>

    <div class="footer">
        Professional Physics Capacitor Simulation © 2026
    </div>

</div>

</body>
</html>
