<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>iOS 26 Glass Sidebar</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: -apple-system, BlinkMacSystemFont, sans-serif;
}

body {
  height: 100vh;
  display: flex;
  background: linear-gradient(135deg, #4facfe, #00f2fe, #a18cd1);
  overflow: hidden;
}

/* ===== SIDEBAR ===== */
.sidebar {
  width: 260px;
  height: 100%;
  padding: 20px;

  /* 🔥 Liquid Glass Effect */
  background: linear-gradient(
    135deg,
    rgba(255,255,255,0.25),
    rgba(255,255,255,0.05)
  );

  backdrop-filter: blur(25px) saturate(180%);
  -webkit-backdrop-filter: blur(25px) saturate(180%);

  border-right: 1px solid rgba(255,255,255,0.2);
  box-shadow: 0 8px 40px rgba(0,0,0,0.25);

  border-radius: 0 20px 20px 0;
  transition: 0.4s ease;
}

/* Logo */
.logo {
  font-size: 22px;
  font-weight: 600;
  margin-bottom: 40px;
  color: white;
}

/* Nav links */
.nav a {
  display: flex;
  align-items: center;
  gap: 12px;

  padding: 12px 15px;
  margin: 10px 0;

  border-radius: 12px;
  color: white;
  text-decoration: none;

  transition: 0.3s;
  position: relative;
}

/* Hover = glass highlight */
.nav a:hover {
  background: rgba(255,255,255,0.15);
  backdrop-filter: blur(20px);
  transform: scale(1.03);
}

/* Active item glow */
.nav a.active {
  background: rgba(255,255,255,0.25);
  box-shadow: 0 0 15px rgba(255,255,255,0.3);
}

/* ===== MAIN CONTENT ===== */
.content {
  flex: 1;
  padding: 40px;
  color: white;
}

/* Toggle button */
.toggle {
  position: absolute;
  top: 20px;
  left: 280px;
  cursor: pointer;

  background: rgba(255,255,255,0.2);
  backdrop-filter: blur(20px);
  border-radius: 10px;
  padding: 10px;

  transition: 0.3s;
}

.toggle:hover {
  background: rgba(255,255,255,0.35);
}

/* Collapsed */
.sidebar.collapsed {
  width: 80px;
}

.sidebar.collapsed .logo,
.sidebar.collapsed span {
  display: none;
}

.sidebar.collapsed + .toggle {
  left: 100px;
}
</style>

</head>
<body>

<div class="sidebar" id="sidebar">
  <div class="logo"> MyApp</div>

  <div class="nav">
    <a href="#" class="active">🏠 <span>Home</span></a>
    <a href="#">📁 <span>Projects</span></a>
    <a href="#">📊 <span>Dashboard</span></a>
    <a href="#">⚙️ <span>Settings</span></a>
  </div>
</div>

<div class="toggle" onclick="toggleSidebar()">☰</div>

<div class="content">
  <h1>iOS 26 Glass UI</h1>
  <p>This is a modern liquid glass sidebar.</p>
</div>

<script>
function toggleSidebar() {
  document.getElementById("sidebar").classList.toggle("collapsed");
}
</script>

</body>
</html>