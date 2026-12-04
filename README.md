[Christmas Tree Love.html](https://github.com/user-attachments/files/35882424/Christmas.Tree.Love.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover" />
<title>Merry Christmas · Christmas Tree</title>
<style>
  html, body {
    height: 100%; width: 100%; margin: 0; background: #000;
    overflow: hidden; position: fixed; inset: 0;
    overscroll-behavior: none;
    -webkit-user-select: none; user-select: none;
    -webkit-touch-callout: none; -webkit-tap-highlight-color: transparent;
  }
  #wrap {
    position: absolute; left: 0; top: 0; width: 1920px; height: 1080px;
    transform-origin: 0 0; will-change: transform;
    cursor: grab;
  }
  #wrap.dragging { cursor: grabbing; }
  canvas {
    position: absolute; left: 0; top: 0; width: 1920px; height: 1080px;
    display: block; touch-action: none;
  }
  #overlay { pointer-events: none; }
</style>
</head>
<body>
<div id="wrap">
  <canvas id="gl"></canvas>
  <canvas id="overlay"></canvas>
</div>
<script>
(function () {
  "use strict";

  // ================== 全局参数（与 tree.py 保持一致） ==================
  var W = 1920, H = 1080;
  var TREE_POINTS = 50000;   // 树粒子
  var GROUND_POINTS = 4000;  // 地面光环
  var STAR_POINTS = 1600;    // 空中亮点
  var HEART_POINTS = 1000;   // 树顶爱心

  var CAM_DIST = 13;         // 相机前后距离
  var CAM_HEIGHT = 6.0;      // 相机高度
  var PITCH = -0.25;         // 俯视角
  var TREE_HEIGHT = 12.0;

  var TAU = Math.PI * 2;

  // 自动旋转角速度（弧度/秒）与原动画保持一致
  var AUTO_SPEED = 0.0045 * 60;
  // 拖拽灵敏度（弧度/像素），在 resize() 中按视口大小自适应，手机端手感与桌面一致
  var DRAG_YAW = 0.005;
  var DRAG_PITCH = 0.004;
  // 俯仰角限制
  var PITCH_MIN = -1.2;
  var PITCH_MAX = 0.35;

  function randInt(a, b) { return a + Math.floor(Math.random() * (b - a + 1)); }
  function randFloat(a, b) { return a + Math.random() * (b - a); }
  function randGauss(mu, sigma) {
    var u = 0, v = 0;
    while (u === 0) u = Math.random();
    while (v === 0) v = Math.random();
    return mu + sigma * Math.sqrt(-2 * Math.log(u)) * Math.cos(TAU * v);
  }

  // ================== 生成圣诞树 ==================
  var posArr = [], colArr = [];
  function pushPoint(x, y, z, r, g, b) {
    posArr.push(x, y, z);
    colArr.push(r / 255, g / 255, b / 255);
  }

  (function genTree() {
    var loops = 9;
    var spiralN = Math.floor(TREE_POINTS * 0.7);

    // 70% 螺旋灯带，底部密、顶部稀
    for (var i = 0; i < spiralN; i++) {
      var u = Math.random();
      var h = Math.pow(u, 1.6);
      var y = TREE_HEIGHT * h + 0.2;

      var baseR = Math.pow(1 - h, 1.1) * 3.2;
      var branchWave = Math.max(0, Math.sin((h * 5.8 + 0.15) * TAU));
      baseR *= 1.0 + 0.65 * branchWave;

      var t = u * loops * TAU;
      var angle = t + randFloat(-0.22, 0.22);
      var r = baseR * randFloat(0.85, 1.08);

      var x = Math.cos(angle) * r;
      var z = Math.sin(angle) * r;

      var midBoost = Math.max(0.15, 1.0 - Math.abs(h - 0.55) * 1.5);
      var baseG = 155 + Math.floor(90 * midBoost);
      var baseB = 185 + Math.floor(70 * midBoost);

      var cr = 255;
      var cg = Math.min(255, baseG + randInt(-15, 20));
      var cb = Math.min(255, baseB + randInt(-15, 35));

      // 8% 高亮小灯
      if (Math.random() < 0.08) {
        cg = 255 - randInt(0, 35);
        cb = Math.min(255, 230 + randInt(0, 25));
      }
      pushPoint(x, y, z, cr, cg, cb);
    }

    // 30% 随机填充，让轮廓更蓬松
    var fillN = TREE_POINTS - spiralN;
    for (var j = 0; j < fillN; j++) {
      var hh = Math.pow(Math.random(), 1.9);
      var yy = TREE_HEIGHT * hh + 0.2 + randFloat(-0.08, 0.08);

      var br = Math.pow(1 - hh, 1.1) * 4.3;
      var bw = Math.max(0, Math.sin((hh * 5.8 + 0.15) * TAU));
      br *= 1.0 + 0.65 * bw;

      var rr = br * Math.sqrt(Math.random());
      var aa = Math.random() * TAU;

      var xx = Math.cos(aa) * rr + randFloat(-0.08, 0.08);
      var zz = Math.sin(aa) * rr + randFloat(-0.08, 0.08);

      pushPoint(xx, yy, zz, 255, randInt(165, 225), randInt(190, 250));
    }
  })();

  // ================== 地面光环 ==================
  (function genGround() {
    var rings = [4.6, 6.0, 7.4, 8.8, 10.2, 11.4];
    for (var i = 0; i < GROUND_POINTS; i++) {
      var ring = rings[Math.floor(Math.random() * rings.length)];
      var r = randGauss(ring, 0.3);
      var theta = Math.random() * TAU;
      var x = Math.cos(theta) * r;
      var z = Math.sin(theta) * r;

      var c = Math.random() < 0.15 ? randInt(235, 255) : randInt(190, 235);
      pushPoint(x, -0.25, z, c, c, 255);
    }
  })();

  // ================== 空中 3D 小亮点 ==================
  (function genStars() {
    // 星域范围随画布扩大，让四周的黑色虚空里也有细节可看
    for (var i = 0; i < STAR_POINTS; i++) {
      var x = randFloat(-24.0, 24.0);
      var z = randFloat(-24.0, 24.0);
      var y = randFloat(3.0, 22.0);
      var base = randInt(215, 255);
      pushPoint(x, y, z, base, base, 255);
    }
  })();

  // ================== 树顶 3D 爱心 ==================
  (function genHeart() {
    var scale = 0.9;
    var topY = TREE_HEIGHT + 0.05;
    var added = 0, guard = 0;

    while (added < HEART_POINTS && guard < 400000) {
      guard++;
      var x = randFloat(-1.3, 1.3);
      var y = randFloat(-1.4, 1.4);

      var f = Math.pow(x * x + y * y - 1, 3) - x * x * Math.pow(y, 3);
      if (f <= 0) {
        var wx = x * scale * 0.8;
        var wy = topY + (y + 1.0) * scale * 0.5;
        var wz = randFloat(-0.18, 0.18);

        var dist = Math.sqrt(x * x + y * y);
        var factor = Math.max(0.35, 1.15 - 0.5 * dist);
        var g = Math.max(120, Math.min(255, Math.floor(130 * factor + 80)));
        var b = Math.max(120, Math.min(255, Math.floor(190 * factor + 70)));
        pushPoint(wx, wy, wz, 255, g, b);
        added++;
      }
    }
  })();

  // ================== WebGL 初始化 ==================
  var glCanvas = document.getElementById("gl");
  var overlay = document.getElementById("overlay");
  var octx = overlay.getContext("2d");
  var gl = glCanvas.getContext("webgl", { antialias: true, alpha: false, depth: false });

  if (!gl) {
    octx.setTransform(1, 0, 0, 1, 0, 0);
    octx.clearRect(0, 0, overlay.width, overlay.height);
    octx.fillStyle = "#fff";
    octx.font = "32px sans-serif";
    octx.textAlign = "center";
    octx.fillText("当前浏览器不支持 WebGL", overlay.width / 2, overlay.height / 2);
    return;
  }

  var VS = [
    "attribute vec3 aPos;",
    "attribute vec3 aColor;",
    "uniform float uAngle;",
    "uniform float uPitch;",
    "uniform vec2 uRes;",
    "uniform float uPoint;",
    "varying vec3 vColor;",
    "const float CAM_DIST_C = 13.0;",
    "const float CAM_HEIGHT_C = 6.0;",
    "const float FOCAL_C = 567.0;",
    "uniform float uZoom;",
    "uniform vec2 uPan;",
    "void main() {",
    "  float cosA = cos(uAngle);",
    "  float sinA = sin(uAngle);",
    "  float xz = aPos.x * cosA - aPos.z * sinA;",
    "  float zz = aPos.x * sinA + aPos.z * cosA;",
    "  float cosP = cos(uPitch);",
    "  float sinP = sin(uPitch);",
    "  float yp = aPos.y * cosP - zz * sinP;",
    "  float zp = aPos.y * sinP + zz * cosP;",
    "  zp += CAM_DIST_C;",
    "  yp -= CAM_HEIGHT_C;",
    "  vColor = aColor;",
    "  if (zp <= 0.1) {",
    "    gl_Position = vec4(0.0, 0.0, 2.0, 1.0);",
    "    gl_PointSize = 0.0;",
    "    return;",
    "  }",
    "  float f = FOCAL_C * uZoom / zp;",
    "  float sx = uRes.x * 0.5 + xz * f + uPan.x;",
    "  float sy = uRes.y * 0.5 - yp * f + uPan.y;",
    "  float nx = (sx / uRes.x) * 2.0 - 1.0;",
    "  float ny = 1.0 - (sy / uRes.y) * 2.0;",
    "  gl_Position = vec4(nx, ny, 0.0, 1.0);",
    "  float size = max(1.0, 3.6 - zp * 0.13);",
    "  gl_PointSize = size * 2.0 * uPoint;",
    "}"
  ].join("\n");

  var FS = [
    "precision mediump float;",
    "varying vec3 vColor;",
    "void main() {",
    "  vec2 d = gl_PointCoord - vec2(0.5, 0.5);",
    "  float r = length(d) * 2.0;",
    "  if (r > 1.0) discard;",
    "  float a = 1.0 - r * r;",
    "  gl_FragColor = vec4(vColor, a);",
    "}"
  ].join("\n");

  function compile(type, src) {
    var s = gl.createShader(type);
    gl.shaderSource(s, src);
    gl.compileShader(s);
    if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) {
      throw new Error(gl.getShaderInfoLog(s));
    }
    return s;
  }

  var program = gl.createProgram();
  gl.attachShader(program, compile(gl.VERTEX_SHADER, VS));
  gl.attachShader(program, compile(gl.FRAGMENT_SHADER, FS));
  gl.linkProgram(program);
  if (!gl.getProgramParameter(program, gl.LINK_STATUS)) {
    throw new Error(gl.getProgramInfoLog(program));
  }
  gl.useProgram(program);

  var aPos = gl.getAttribLocation(program, "aPos");
  var aColor = gl.getAttribLocation(program, "aColor");
  var uAngle = gl.getUniformLocation(program, "uAngle");
  var uPitch = gl.getUniformLocation(program, "uPitch");
  var uZoom = gl.getUniformLocation(program, "uZoom");
  var uPan = gl.getUniformLocation(program, "uPan");
  var uRes = gl.getUniformLocation(program, "uRes");
  var uPoint = gl.getUniformLocation(program, "uPoint");

  var posBuf = gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER, posBuf);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(posArr), gl.STATIC_DRAW);
  gl.enableVertexAttribArray(aPos);
  gl.vertexAttribPointer(aPos, 3, gl.FLOAT, false, 0, 0);

  var colBuf = gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER, colBuf);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(colArr), gl.STATIC_DRAW);
  gl.enableVertexAttribArray(aColor);
  gl.vertexAttribPointer(aColor, 3, gl.FLOAT, false, 0, 0);

  gl.uniform2f(uRes, W, H);

  var pointCount = posArr.length / 3;

  gl.clearColor(0, 0, 0, 1);
  gl.enable(gl.BLEND);
  gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA);

  // ================== 视角控制：自动旋转 + 单指旋转 + 双指缩放/平移 ==================
  var angle = 0.0;              // 水平旋转角
  var pitch = PITCH;            // 俯仰角
  var zoom = 1.0;               // 焦距缩放（放大后可看清粒子细节）
  var panX = 0.0, panY = 0.0;   // 画面平面平移（1920×1080 画布像素）

  var ZOOM_MIN = 0.25;
  var ZOOM_MAX = 40.0;

  // 画布在页面中的缩放与偏移（resize() 中更新）
  var viewScale = 1, viewLeft = 0, viewTop = 0;

  var dragging = false;
  var lastX = 0, lastY = 0;

  function clampZoom(z) {
    return z < ZOOM_MIN ? ZOOM_MIN : (z > ZOOM_MAX ? ZOOM_MAX : z);
  }

  function clampPan() {
    // 无论缩放到多少，都留出足够大的虚空范围供镜头平移
    var limX = W * Math.max(zoom, 1) * 0.75;
    var limY = H * Math.max(zoom, 1) * 0.75;
    if (panX < -limX) panX = -limX;
    if (panX > limX) panX = limX;
    if (panY < -limY) panY = -limY;
    if (panY > limY) panY = limY;
  }

  // CSS 屏幕坐标 -> 1920×1080 画布坐标
  function toSceneX(cssX) { return (cssX - viewLeft) / viewScale; }
  function toSceneY(cssY) { return (cssY - viewTop) / viewScale; }

  // 双指手势：以双指中点为锚点缩放，同时跟随双指中点平移
  function applyGesture(startDist, startZoom, baseX, baseY, dist, midX, midY) {
    if (startDist > 0 && dist > 0) {
      zoom = clampZoom(startZoom * dist / startDist);
    }
    var sx = toSceneX(midX);
    var sy = toSceneY(midY);
    var ratio = zoom / startZoom;
    panX = (sx - W / 2) - ratio * baseX;
    panY = (sy - H / 2) - ratio * baseY;
    clampPan();
  }

  function startDrag(x, y) {
    dragging = true;
    lastX = x;
    lastY = y;
    wrap.classList.add("dragging");
  }

  function moveDrag(x, y) {
    if (!dragging) return;
    var dx = x - lastX;
    var dy = y - lastY;
    lastX = x;
    lastY = y;

    angle -= dx * DRAG_YAW;
    pitch += dy * DRAG_PITCH;

    if (pitch < PITCH_MIN) pitch = PITCH_MIN;
    if (pitch > PITCH_MAX) pitch = PITCH_MAX;
  }

  function endDrag() {
    if (!dragging) return;
    dragging = false;
    wrap.classList.remove("dragging");
  }

  if (window.PointerEvent) {
    // 桌面鼠标 + 支持 Pointer Events 的移动端浏览器（含 iPad）
    var activePointers = [];
    var pinchStartDist = 0;
    var pinchStartZoom = 1;
    var pinchBaseX = 0, pinchBaseY = 0;

    var pointerById = function (id) {
      for (var i = 0; i < activePointers.length; i++) {
        if (activePointers[i].id === id) return activePointers[i];
      }
      return null;
    };

    var pointersSpan = function () {
      if (activePointers.length < 2) return 0;
      var dx = activePointers[0].x - activePointers[1].x;
      var dy = activePointers[0].y - activePointers[1].y;
      return Math.sqrt(dx * dx + dy * dy);
    };

    var pointersMid = function () {
      return {
        x: (activePointers[0].x + activePointers[1].x) * 0.5,
        y: (activePointers[0].y + activePointers[1].y) * 0.5
      };
    };

    var beginPinch = function () {
      pinchStartDist = pointersSpan();
      pinchStartZoom = zoom;
      var m = pointersMid();
      pinchBaseX = toSceneX(m.x) - W / 2 - panX;
      pinchBaseY = toSceneY(m.y) - H / 2 - panY;
    };

    glCanvas.addEventListener("pointerdown", function (e) {
      if (e.pointerType === "mouse" && e.button !== 0) return;
      activePointers.push({ id: e.pointerId, x: e.clientX, y: e.clientY });
      if (glCanvas.setPointerCapture) {
        try { glCanvas.setPointerCapture(e.pointerId); } catch (err) {}
      }
      if (activePointers.length === 1) {
        startDrag(e.clientX, e.clientY);
      } else if (activePointers.length === 2) {
        // 第二根手指落下：暂停旋转，记录双指起始状态
        beginPinch();
      }
      e.preventDefault();
    });

    glCanvas.addEventListener("pointermove", function (e) {
      var p = pointerById(e.pointerId);
      if (p) {
        p.x = e.clientX;
        p.y = e.clientY;
      }

      if (activePointers.length >= 2) {
        // 双指缩放 + 平移
        var m = pointersMid();
        applyGesture(pinchStartDist, pinchStartZoom, pinchBaseX, pinchBaseY,
                     pointersSpan(), m.x, m.y);
      } else {
        moveDrag(e.clientX, e.clientY);
      }
      if (activePointers.length) e.preventDefault();
    });

    var onPointerEnd = function (e) {
      activePointers = activePointers.filter(function (p) { return p.id !== e.pointerId; });
      if (glCanvas.releasePointerCapture && e.pointerId !== undefined) {
        try { glCanvas.releasePointerCapture(e.pointerId); } catch (err) {}
      }
      pinchStartDist = 0;
      if (activePointers.length === 1) {
        // 松开一指后，用剩下那根手指继续旋转
        startDrag(activePointers[0].x, activePointers[0].y);
      } else {
        endDrag();
      }
    };
    glCanvas.addEventListener("pointerup", onPointerEnd);
    glCanvas.addEventListener("pointercancel", onPointerEnd);
    window.addEventListener("pointerup", onPointerEnd);
  } else {
    // 老版本 iOS / 不支持 Pointer Events 的浏览器：鼠标 + 触摸兜底
    var pinchStartDist2 = 0;
    var pinchStartZoom2 = 1;
    var pinchBaseX2 = 0, pinchBaseY2 = 0;

    var touchesSpan = function (ts) {
      if (ts.length < 2) return 0;
      var dx = ts[0].clientX - ts[1].clientX;
      var dy = ts[0].clientY - ts[1].clientY;
      return Math.sqrt(dx * dx + dy * dy);
    };

    var touchesMid = function (ts) {
      return {
        x: (ts[0].clientX + ts[1].clientX) * 0.5,
        y: (ts[0].clientY + ts[1].clientY) * 0.5
      };
    };

    var beginPinch2 = function (ts) {
      pinchStartDist2 = touchesSpan(ts);
      pinchStartZoom2 = zoom;
      var m = touchesMid(ts);
      pinchBaseX2 = toSceneX(m.x) - W / 2 - panX;
      pinchBaseY2 = toSceneY(m.y) - H / 2 - panY;
    };

    glCanvas.addEventListener("mousedown", function (e) {
      if (e.button !== 0) return;
      startDrag(e.clientX, e.clientY);
      e.preventDefault();
    });

    window.addEventListener("mousemove", function (e) {
      if (dragging) moveDrag(e.clientX, e.clientY);
    });

    window.addEventListener("mouseup", endDrag);

    glCanvas.addEventListener("touchstart", function (e) {
      if (e.touches.length >= 2) {
        if (!dragging) startDrag(e.touches[0].clientX, e.touches[0].clientY);
        beginPinch2(e.touches);
      } else {
        var t = e.touches[0];
        if (t) startDrag(t.clientX, t.clientY);
        pinchStartDist2 = 0;
      }
      e.preventDefault();
    }, { passive: false });

    glCanvas.addEventListener("touchmove", function (e) {
      if (e.touches.length >= 2) {
        var m = touchesMid(e.touches);
        applyGesture(pinchStartDist2, pinchStartZoom2, pinchBaseX2, pinchBaseY2,
                     touchesSpan(e.touches), m.x, m.y);
      } else if (e.touches.length === 1) {
        moveDrag(e.touches[0].clientX, e.touches[0].clientY);
      }
      e.preventDefault();
    }, { passive: false });

    glCanvas.addEventListener("touchend", function (e) {
      pinchStartDist2 = 0;
      if (e.touches.length === 1) {
        startDrag(e.touches[0].clientX, e.touches[0].clientY);
      } else if (e.touches.length === 0) {
        endDrag();
      }
    });
    glCanvas.addEventListener("touchcancel", function () {
      pinchStartDist2 = 0;
      endDrag();
    });
  }

  // 桌面端滚轮 / 触控板双指缩放
  glCanvas.addEventListener("wheel", function (e) {
    zoom = clampZoom(zoom * Math.exp(-e.deltaY * 0.0015));
    clampPan();
    e.preventDefault();
  }, { passive: false });

  // ================== 左上角 Logo：花体 love + 爱心（幻星粉） ==================
  function drawText() {
    octx.clearRect(0, 0, W, H);

    var x = 90;
    var y = H / 3 + 40;
    var size = 130;

    // 幻星粉渐变：浅粉高光 -> 亮粉 -> 深粉
    var grad = octx.createLinearGradient(x, y - size, x + 380, y + 30);
    grad.addColorStop(0, "#ffd9ec");
    grad.addColorStop(0.5, "#ff8ec6");
    grad.addColorStop(1, "#ff4f9d");

    octx.save();
    octx.textBaseline = "alphabetic";
    octx.font = size + "px 'Brush Script MT','Segoe Script','Snell Roundhand','Apple Chancery','Lucida Handwriting','URW Chancery L',cursive";
    octx.fillStyle = grad;
    octx.shadowColor = "rgba(255,120,190,0.85)";
    octx.shadowBlur = 28;

    octx.fillText("love", x, y);
    var tw = octx.measureText("love").width;

    // 爱心
    var hx = x + tw + 44;
    var hy = y - 48;
    octx.beginPath();
    octx.moveTo(hx, hy + 26);
    octx.bezierCurveTo(hx - 52, hy - 8, hx - 34, hy - 56, hx, hy - 22);
    octx.bezierCurveTo(hx + 34, hy - 56, hx + 52, hy - 8, hx, hy + 26);
    octx.closePath();
    octx.fill();

    octx.restore();
  }

  // ================== 尺寸自适应 ==================
  var wrap = document.getElementById("wrap");
  var dpr = 1;

  function resize() {
    var vw = window.innerWidth;
    var vh = window.innerHeight;
    var scale = Math.min(vw / W, vh / H);
    var left = (vw - W * scale) / 2;
    var top = (vh - H * scale) / 2;

    viewScale = scale;
    viewLeft = left;
    viewTop = top;

    wrap.style.transform = "scale(" + scale + ")";
    wrap.style.left = left + "px";
    wrap.style.top = top + "px";

    // 灵敏度随视口大小自适应：横拖满屏约 172°，竖拖满屏可覆盖整个俯仰范围
    DRAG_YAW = 3.0 / Math.max(320, vw);
    DRAG_PITCH = 1.8 / Math.max(240, vh);

    dpr = Math.min(window.devicePixelRatio || 1, 2);
    var bw = Math.round(W * dpr);
    var bh = Math.round(H * dpr);

    if (glCanvas.width !== bw || glCanvas.height !== bh) {
      glCanvas.width = bw;
      glCanvas.height = bh;
      overlay.width = bw;
      overlay.height = bh;
      gl.viewport(0, 0, bw, bh);
      octx.setTransform(dpr, 0, 0, dpr, 0, 0);
      gl.uniform1f(uPoint, dpr);
    }
  }
  window.addEventListener("resize", resize);
  window.addEventListener("orientationchange", resize);
  // 移动端地址栏收起/展开时同步尺寸
  if (window.visualViewport) {
    window.visualViewport.addEventListener("resize", resize);
  }

  resize();

  // ================== 主循环（锁定 60fps） ==================
  var FRAME_MS = 1000 / 60;
  var last = performance.now();

  function frame(now) {
    requestAnimationFrame(frame);

    var elapsed = now - last;
    // 高刷屏上丢弃多余帧，稳定在 60fps（-0.5ms 容差避免 60Hz 屏误跳帧）
    if (elapsed < FRAME_MS - 0.5) return;
    var dt = Math.min(elapsed / 1000, 0.05);
    last = now;

    // 未拖拽时自动旋转；拖拽时保持当前视角不动
    if (!dragging) {
      angle += AUTO_SPEED * dt;
    }

    gl.clear(gl.COLOR_BUFFER_BIT);
    gl.uniform1f(uAngle, angle);
    gl.uniform1f(uPitch, pitch);
    gl.uniform1f(uZoom, zoom);
    gl.uniform2f(uPan, panX, panY);
    gl.drawArrays(gl.POINTS, 0, pointCount);

    drawText();
  }
  requestAnimationFrame(frame);
})();
</script>
</body>
</html>
