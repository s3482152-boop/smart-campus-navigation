<!DOCTYPE html>
<html lang="en">

<link rel="manifest" href="./manifest.webmanifest">
<meta name="theme-color" content="#6d28d9">
<meta name="mobile-web-app-capable" content="yes">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

<link rel="manifest" href="./manifest.webmanifest">
<meta name="theme-color" content="#6d28d9">
<meta name="mobile-web-app-capable" content="yes">

  <title>Smart Campus Navigation - IIMT University</title>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <style>
    :root {
      --primary: #6d28d9;
      --primary-dark: #4c1d95;
      --primary-light: #ede9fe;
      --accent: #a78bfa;
      --background: #f6f4ff;
      --surface: #ffffff;
      --text: #241b35;
      --muted: #6b6478;
      --border: #e7e0f2;
      --shadow: 0 10px 28px rgba(64, 35, 112, .09);
    }

    body.dark-mode {
      --background: #171326;
      --surface: #241d35;
      --text: #f5f0ff;
      --muted: #c1b7d4;
      --border: #403653;
      --primary-light: #39275b;
      --shadow: 0 10px 28px rgba(0, 0, 0, .25);
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background: var(--background);
      color: var(--text);
      line-height: 1.6;
      transition: background .25s, color .25s;
    }

    header {
      background: linear-gradient(135deg, #4c1d95, #6d28d9 55%, #8b5cf6);
      color: white;
      padding: 30px 18px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    header h1 {
      margin: 0 0 10px;
      font-size: clamp(28px, 4vw, 42px);
      font-weight: 800;
      letter-spacing: 0.5px;
      text-shadow: 0 3px 12px rgba(0, 0, 0, 0.2);
    }

    header {
      background:
        radial-gradient(circle at 15% 20%, rgba(255, 255, 255, .18), transparent 30%),
        linear-gradient(120deg, #35106d, #6d28d9 55%, #9b6bff);
      padding: 42px 20px;
      box-shadow: 0 8px 25px rgba(76, 29, 149, .2);
    }

    header p {
      margin: 6px 0;
      color: #eee7ff;
      letter-spacing: 0.4px;
    }

    .header-actions {
      position: absolute;
      top: 16px;
      right: 18px;
      z-index: 2;
    }

    nav {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
      padding: 12px;
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 500;
    }

    nav a {
      color: var(--primary);
      text-decoration: none;
      font-weight: 700;
      font-size: 13px;
      padding: 7px 11px;
      border-radius: 20px;
    }

    nav a:hover {
      background: var(--primary-light);
    }

    .container {
      width: min(1120px, 93%);
      margin: 24px auto 45px;
    }

    nav a {
      transition: all .25s ease;
      border: 1px solid transparent;
    }

    nav a:hover {
      background: var(--primary-light);
      border-color: var(--border);
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(109, 40, 217, .12);
    }

    .welcome {
      background: linear-gradient(120deg, var(--primary-light), var(--surface));
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 20px 22px;
      margin-bottom: 20px;
    }

    .welcome h2 {
      margin: 0 0 5px;
      color: var(--primary);
    }

    .welcome p {
      margin: 0;
      color: var(--muted);
    }

    .panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 22px;
      margin: 18px 0;
      box-shadow: var(--shadow);
    }

    .panel h2 {
      margin: 0 0 15px;
      color: var(--primary);
      font-size: 22px;
    }

    .two-column,
    .three-column,
    .stats-grid,
    .search-grid {
      display: grid;
      gap: 15px;
    }

    .two-column {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .three-column {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }

    .stats-grid {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }

    .search-grid {
      grid-template-columns: 1.4fr 1fr auto;
      align-items: end;
    }

    label {
      display: block;
      font-weight: 700;
      margin-bottom: 6px;
    }

    input,
    select,
    textarea {
      width: 100%;
      padding: 12px 13px;
      border: 1px solid var(--border);
      border-radius: 10px;
      background: var(--surface);
      color: var(--text);
      font: inherit;
      outline: none;
    }

    input:focus,
    select:focus,
    textarea:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px rgba(167, 139, 250, .2);
    }

    textarea {
      min-height: 100px;
      resize: vertical;
    }

    button,
    .button-link {
      border: 0;
      border-radius: 10px;
      padding: 11px 16px;
      background: var(--primary);
      color: white;
      font-weight: 700;
      cursor: pointer;
      font: inherit;
      text-decoration: none;
      display: inline-block;
    }

    button.secondary {
      background: var(--primary-light);
      color: var(--primary);
    }

    button.ghost {
      background: transparent;
      color: var(--primary);
      border: 1px solid var(--border);
    }

    .button-row {
      display: flex;
      flex-wrap: wrap;
      gap: 9px;
      margin-top: 12px;
    }

    #interactiveMap {
      height: 450px;
      width: 100%;
      border-radius: 14px;
      border: 1px solid var(--border);
      z-index: 1;
    }

    .status {
      margin-top: 12px;
      padding: 11px 13px;
      border-radius: 10px;
      background: var(--primary-light);
      color: var(--text);
      min-height: 44px;
    }

    .status.error {
      background: #fee2e2;
      color: #991b1b;
    }

    .status.success {
      background: #dcfce7;
      color: #166534;
    }

    .info-card,
    .feature-card,
    .notice-card {
      padding: 16px;
      border: 1px solid var(--border);
      border-radius: 14px;
      background: var(--surface);
    }

    .feature-card .emoji {
      font-size: 27px;
    }

    .feature-card p,
    .info-card p,
    .notice-card p {
      margin: 5px 0 0;
      color: var(--muted);
    }

    .stats-card {
      background: linear-gradient(135deg, var(--primary-light), var(--surface));
      padding: 17px;
      border: 1px solid var(--border);
      border-radius: 14px;
    }

    .stats-card strong {
      display: block;
      font-size: 28px;
      color: var(--primary);
    }

    .stats-card span {
      color: var(--muted);
      font-size: 13px;
    }

    .list-clean {
      list-style: none;
      padding: 0;
      margin: 0;
    }

    .list-clean li {
      padding: 9px 0;
      border-bottom: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      gap: 12px;
    }

    .pill {
      display: inline-block;
      border-radius: 30px;
      padding: 3px 9px;
      font-size: 12px;
      background: var(--primary-light);
      color: var(--primary);
      font-weight: 700;
    }

    .muted {
      color: var(--muted);
    }

    .small {
      font-size: 13px;
      color: var(--muted);
    }

    .map-note {
      margin: 10px 0 0;
      font-size: 13px;
      color: var(--muted);
    }

    .hidden {
      display: none !important;
    }

    footer {
      text-align: center;
      padding: 25px 15px;
      background: #28134b;
      color: #eee7ff;
      margin-top: 35px;
    }

    footer p {
      margin: 4px;
    }

    @media (max-width: 760px) {

      .search-grid,
      .two-column,
      .three-column,
      .stats-grid {
        grid-template-columns: 1fr;
      }

      .header-actions {
        position: static;
        margin-bottom: 12px;
      }

      #interactiveMap {
        height: 360px;
      }

      .panel {
        padding: 17px;
      }
    }

    /* MAP LEGEND */
    .map-legend {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 12px;
      padding: 14px;
      margin-top: 12px;
      background: var(--primary-light);
      border-radius: 12px;
      font-size: 13px;
    }

    .map-legend span {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .legend-dot {
      width: 11px;
      height: 11px;
      display: inline-block;
      border-radius: 50%;
    }

    .library-dot {
      background: #2563eb;
    }

    .pharmacy-dot {
      background: #16a34a;
    }

    .canteen-dot {
      background: #f59e0b;
    }

    .department-dot {
      background: #7c3aed;
    }

    .selected-dot {
      background: #ef4444;
      border: 2px solid white;
      outline: 1px solid #ef4444;
    }

    /* =================================
   MODERN THREE-COLUMN DASHBOARD
================================= */

    @media (min-width: 1100px) {

      .container {
        width: min(1600px, 96%);
        display: grid;
        grid-template-columns:
          minmax(250px, 0.85fr) minmax(420px, 1.4fr) minmax(250px, 0.85fr);
        grid-template-areas:
          "welcome welcome welcome"
          "clock info ai"
          "quick map recent"
          "search map analytics"
          "facilities facilities facilities"
          "notices feedback about";
        gap: 18px;
        align-items: start;
      }

      .container>section {
        margin: 0;
        min-width: 0;
      }

      .welcome {
        grid-area: welcome;
      }

      #campusClock {
        grid-area: clock;
      }

      #campusInfo {
        grid-area: info;
      }

      #quickAccess {
        grid-area: quick;
      }

      #search {
        grid-area: search;
      }

      #map {
        grid-area: map;
      }

      #aiAssistant {
        grid-area: ai;
      }

      #recent {
        grid-area: recent;
      }

      #analytics {
        grid-area: analytics;
      }

      #facilities {
        grid-area: facilities;
      }

      #notices {
        grid-area: notices;
      }

      #feedback {
        grid-area: feedback;
      }

      .container>section:last-child {
        grid-area: about;
      }

      #interactiveMap {
        height: 570px;
      }

      #campusInfo .three-column {
        grid-template-columns: 1fr;
      }
    }

    /* Modern card appearance */

    .panel,
    .welcome {
      border-radius: 18px;
      box-shadow: 0 8px 25px rgba(76, 29, 149, 0.09);
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .panel:hover {
      box-shadow: 0 12px 30px rgba(76, 29, 149, 0.14);
    }

    .panel h2 {
      letter-spacing: -0.3px;
    }

    button {
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    button:hover {
      transform: translateY(-2px);
      box-shadow: 0 5px 14px rgba(109, 40, 217, 0.2);
    }

    /* =================================
   AI ASSISTANT DESIGN
================================= */

    #aiAssistant {
      background: linear-gradient(145deg,
          var(--surface),
          var(--primary-light));
      border: 1px solid var(--border);
    }

    #aiAssistant h2 {
      font-size: 23px;
    }

    #aiAssistant input {
      border-radius: 12px;
      padding: 14px;
    }

    #aiAssistant .button-row button {
      border-radius: 12px;
    }

    /* AI result styling */

    #aiResult {
      border-left: 4px solid var(--primary);
      border-radius: 12px;
      padding: 16px;
      line-height: 1.8;
    }

    /* =================================
   ANALYTICS DASHBOARD DESIGN
================================= */

    #analytics {
      background: linear-gradient(145deg,
          var(--surface),
          var(--primary-light));
    }

    .stats-card {
      border-radius: 16px;
      padding: 20px;
      transition: transform .25s ease,
        box-shadow .25s ease;
    }

    .stats-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 22px rgba(109, 40, 217, .15);
    }

    .stats-card strong {
      font-size: 32px;
      font-weight: 800;
    }

    #analyticsChart {
      padding: 14px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
    }

    /* =================================
   CAMPUS FACILITY CARDS
================================= */

    .feature-card {
      border-radius: 16px;
      transition: all .25s ease;
    }

    .feature-card:hover {
      transform: translateY(-5px);
      border-color: var(--accent);
      box-shadow: 0 8px 20px rgba(109, 40, 217, .12);
    }

    .feature-card h3 {
      color: var(--primary);
    }

    /* =================================
   PROFESSIONAL CAMPUS MAP
================================= */

    #map {
      background: linear-gradient(145deg,
          var(--surface),
          var(--primary-light));
      border: 1px solid var(--border);
      border-radius: 20px;
      overflow: hidden;
    }

    #map h2 {
      font-size: 25px;
      margin-bottom: 18px;
    }

    #interactiveMap {
      height: 570px;
      border: 3px solid var(--surface);
      border-radius: 16px;
      box-shadow: 0 8px 22px rgba(76, 29, 149, .15);
      overflow: hidden;
    }

    /* Map action buttons */

    #map .button-row {
      gap: 10px;
    }

    #map button,
    #map .button-link {
      border-radius: 12px;
      padding: 12px 16px;
    }

    /* Map legend */

    .map-legend {
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 15px;
      gap: 14px;
    }

    /* Route distance cards */

    #search .info-card {
      background: linear-gradient(135deg,
          var(--primary-light),
          var(--surface));
      border-radius: 15px;
      padding: 18px;
    }

    #search .info-card h3 {
      color: var(--primary);
    }

    /* Mobile map adjustment */

    @media (max-width: 760px) {
      #interactiveMap {
        height: 380px;
      }
    }

    /* =================================
   QUICK CAMPUS ACCESS DESIGN
================================= */

    #quickAccess {
      background: linear-gradient(145deg,
          var(--surface),
          var(--primary-light));
    }

    #quickAccess .three-column {
      gap: 12px;
    }

    #quickAccess button {
      min-height: 75px;
      border-radius: 15px;
      font-size: 14px;
      font-weight: 700;
      border: 1px solid var(--border);
      box-shadow: 0 4px 12px rgba(76, 29, 149, .07);
      transition: all .25s ease;
    }

    #quickAccess button:hover {
      background: linear-gradient(135deg,
          #6d28d9,
          #9b6bff);
      color: white;
      transform: translateY(-4px);
      box-shadow: 0 9px 20px rgba(109, 40, 217, .22);
    }

    /* Campus information cards */

    #campusInfo .info-card {
      border-radius: 15px;
      transition: all .25s ease;
    }

    #campusInfo .info-card:hover {
      transform: translateY(-3px);
      border-color: var(--accent);
    }

    /* Recent destinations */

    #recent li {
      align-items: center;
    }

    #recent li button {
      padding: 8px 12px;
      font-size: 12px;
    }

    /* Notice cards */

    .notice-card {
      border-radius: 15px;
      transition: all .25s ease;
    }

    .notice-card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow);
    }

    /* =================================
   FINAL DASHBOARD FINISHING TOUCH
================================= */

    body {
      font-family: "Segoe UI", Arial, sans-serif;
      letter-spacing: 0.1px;
    }

    .panel {
      animation: fadeUp .55s ease both;
    }

    @keyframes fadeUp {
      from {
        opacity: 0;
        transform: translateY(15px);
      }

      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* Welcome section */

    .welcome {
      padding: 28px;
      border-radius: 20px;
      background: linear-gradient(120deg,
          var(--primary-light),
          var(--surface));
    }

    .welcome h2 {
      font-size: 27px;
    }

    /* Live clock */

    #campusClock {
      text-align: center;
    }

    #liveClock {
      font-size: 32px;
      color: var(--primary);
      font-weight: 800;
      margin: 8px 0;
    }

    #liveDate {
      color: var(--muted);
    }

    /* Buttons */

    button,
    .button-link {
      font-weight: 700;
      transition: all .25s ease;
    }

    /* Footer */

    footer {
      background: linear-gradient(120deg,
          #28134b,
          #5b21b6,
          #7c3aed);
      padding: 32px 15px;
    }

    /* Respect reduced-motion preferences */

    @media (prefers-reduced-motion: reduce) {

      *,
      *::before,
      *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
      }
    }

    /* ===== PREMIUM BLUE & PURPLE THEME ===== */

    :root {
      --primary-blue: #2563eb;
      --secondary-blue: #3b82f6;
      --primary-purple: #7c3aed;
      --light-purple: #a78bfa;
      --bg-color: #f4f6ff;
      --card-bg: #ffffff;
      --text-dark: #172554;
      --text-light: #64748b;
    }

    /* Main Background */
    body {
      background: var(--bg-color);
      color: var(--text-dark);
      font-family: 'Segoe UI', sans-serif;
    }

    /* Main Headings */
    h1,
    h2,
    h3 {
      color: var(--text-dark);
      font-weight: 700;
    }

    /* Header */
    header {
      background: linear-gradient(120deg, #2563eb, #7c3aed);
      color: white;
      padding: 25px;
      border-radius: 16px;
      box-shadow: 0 8px 25px rgba(79, 70, 229, 0.2);
    }

    /* Buttons */
    button {
      background: linear-gradient(120deg, #2563eb, #7c3aed);
      color: white;
      border: none;
      border-radius: 10px;
      padding: 11px 20px;
      cursor: pointer;
      transition: 0.3s ease;
    }

    button:hover {
      transform: translateY(-3px);
      box-shadow: 0 7px 18px rgba(99, 102, 241, 0.3);
    }

    /* Input Fields */
    input,
    select {
      border: 1px solid #dbe3ff;
      border-radius: 10px;
      padding: 12px;
      outline: none;
    }

    input:focus,
    select:focus {
      border-color: #7c3aed;
      box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.12);
    }

    /* Cards and Sections */
    .card,
    .dashboard-card,
    .analytics-card {
      background: white;
      border: 1px solid #e5e7ff;
      border-radius: 16px;
      padding: 20px;
      box-shadow: 0 5px 20px rgba(37, 99, 235, 0.07);
      transition: 0.3s ease;
    }

    .card:hover,
    .dashboard-card:hover,
    .analytics-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 10px 25px rgba(124, 58, 237, 0.12);
    }

    /* Section Styling */
    section {
      border-radius: 16px;
    }

    /* Links */
    a {
      color: var(--primary-blue);
      text-decoration: none;
    }

    a:hover {
      color: var(--primary-purple);
    }

    /* Smooth Scrolling */
    html {
      scroll-behavior: smooth;
    }

    /* ===== VIBRANT BLUE PURPLE UPGRADE ===== */

    /* Page background */
    body {
      background: #eef2ff !important;
      color: #1e1b4b;
    }

    /* Header */
    header {
      background: linear-gradient(110deg, #1746d1, #5424c9, #7928d2) !important;
      color: #ffffff !important;
      box-shadow: 0 8px 25px rgba(79, 70, 229, 0.3) !important;
    }

    /* Navigation */
    nav {
      background: #ffffff !important;
      box-shadow: 0 4px 15px rgba(49, 46, 129, 0.10);
    }

    nav a {
      color: #4338ca !important;
      font-weight: 700 !important;
    }

    nav a:hover {
      color: #7c3aed !important;
    }

    /* All dashboard cards */
    .card,
    .dashboard-card,
    .analytics-card,
    section,
    [class*="card"],
    [class*="panel"] {
      background: #ffffff !important;
      border: 1px solid #d9ddff !important;
      border-radius: 16px !important;
      box-shadow: 0 6px 20px rgba(67, 56, 202, 0.12) !important;
    }

    /* Headings */
    h1,
    h2,
    h3,
    h4 {
      color: #4338ca !important;
      font-weight: 800 !important;
    }

    /* Buttons */
    button {
      background: linear-gradient(110deg, #2563eb, #6d28d9) !important;
      color: white !important;
      font-weight: 700 !important;
      border: none !important;
      box-shadow: 0 4px 12px rgba(79, 70, 229, 0.22);
    }

    button:hover {
      background: linear-gradient(110deg, #1d4ed8, #581cba) !important;
      transform: translateY(-2px);
    }

    /* Input fields */
    input,
    select,
    textarea {
      background: #ffffff !important;
      border: 1px solid #c7d2fe !important;
      color: #1e1b4b !important;
    }

    /* Analytics numbers */
    .analytics-card strong,
    .stat-number {
      color: #6d28d9 !important;
      font-weight: 900 !important;
    }

    /* AI assistant */
    .ai-assistant,
    #aiAssistant {
      border: 1px solid #c4b5fd !important;
      box-shadow: 0 6px 22px rgba(124, 58, 237, 0.15);
    }

    /* Text readability */
    p,
    label,
    span {
      line-height: 1.6;
    }

    /* Header text visibility fix */
    header h1,
    header h2,
    header h3,
    header p,
    header span {
      color: #ffffff !important;
    }

    /* Premium header glow */
    header {
      background: linear-gradient(120deg,
          #1746d1,
          #5424c9,
          #7928d2) !important;
    }

    /* Improve welcome section */
    .welcome-section {
      border-left: 5px solid #6d28d9 !important;
    }

    /* =====================================
   IIMT PREMIUM DASHBOARD FINAL LAYOUT
   BLUE + PURPLE THEME
===================================== */

    :root {
      --primary: #3155d9;
      --primary-dark: #4520a8;
      --primary-light: #e9edff;
      --accent: #8055ed;
      --background: #f1f4ff;
      --border: #dce2ff;
      --shadow: 0 8px 24px rgba(49, 85, 217, 0.12);
    }

    /* Main page */
    body {
      background: #f1f4ff !important;
      color: #202b55;
      font-family: 'Segoe UI', Arial, sans-serif;
    }

    /* Header */
    header {
      background: linear-gradient(120deg,
          #1746d1,
          #4930ce,
          #7928d2) !important;
      border-radius: 0 0 14px 14px;
      padding: 35px 20px !important;
    }

    /* Navigation - prevent overlapping */
    nav {
      position: relative !important;
      top: auto !important;
      z-index: 10 !important;
      background: #ffffff !important;
      padding: 14px !important;
      border-bottom: 2px solid #e0e7ff;
      box-shadow: 0 4px 15px rgba(49, 85, 217, 0.10);
    }

    nav a {
      color: #4338ca !important;
      font-weight: 700;
      border-radius: 9px;
      padding: 9px 13px;
    }

    nav a:hover {
      background: #e9edff !important;
    }

    /* Desktop dashboard grid */
    @media (min-width: 1100px) {

      .container {
        width: min(1500px, 96%) !important;

        display: grid;

        grid-template-columns:
          minmax(240px, 0.85fr) minmax(420px, 1.5fr) minmax(240px, 0.85fr);

        grid-template-areas:
          "welcome welcome welcome"
          "clock info ai"
          "quick map recent"
          "search map analytics"
          "building emergency emergency"
          "facilities facilities facilities"
          "notices feedback about";

        gap: 18px !important;
        align-items: start;
      }

      .container>section {
        margin: 0 !important;
        min-width: 0;
      }

      .welcome {
        grid-area: welcome;
      }

      #campusClock {
        grid-area: clock;
      }

      #campusInfo {
        grid-area: info;
      }

      #aiAssistant {
        grid-area: ai;
      }

      #quickAccess {
        grid-area: quick;
      }

      #map {
        grid-area: map;
      }

      #recent {
        grid-area: recent;
      }

      #search {
        grid-area: search;
      }

      #analytics {
        grid-area: analytics;
      }

      #buildingInfo {
        grid-area: building;
      }

      #emergencyAssistance {
        grid-area: emergency;
      }

      #facilities {
        grid-area: facilities;
      }

      #notices {
        grid-area: notices;
      }

      #feedback {
        grid-area: feedback;
      }

      .container>section:last-child {
        grid-area: about;
      }

      #campusInfo .three-column {
        grid-template-columns: 1fr;
      }

      #interactiveMap {
        height: 540px !important;
      }
    }

    /* Tablet layout */
    @media (min-width: 761px) and (max-width: 1099px) {
      .container {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 16px;
      }

      .welcome,
      #map,
      #facilities,
      #notices,
      #feedback,
      #emergencyAssistance {
        grid-column: 1 / -1;
      }
    }

    /* Mobile layout */
    @media (max-width: 760px) {
      .container {
        display: flex;
        flex-direction: column;
        gap: 14px;
      }

      .container>section {
        width: 100%;
      }

      #interactiveMap {
        height: 360px !important;
      }

      nav {
        gap: 5px;
      }

      nav a {
        font-size: 12px;
      }
    }

    /* Premium dashboard cards */
    .panel,
    .welcome {
      background: #ffffff !important;
      border: 1px solid #dce2ff !important;
      border-radius: 17px !important;
      padding: 20px !important;
      box-shadow: 0 7px 22px rgba(49, 85, 217, 0.10) !important;
    }

    /* Headings */
    .panel h2,
    .welcome h2 {
      color: #4338ca !important;
      font-weight: 800;
    }

    /* Buttons */
    button,
    .button-link {
      background: linear-gradient(110deg,
          #2563eb,
          #7136db) !important;
      color: #ffffff !important;
      border-radius: 10px !important;
      font-weight: 700;
      transition: 0.25s ease;
    }

    button:hover,
    .button-link:hover {
      background: linear-gradient(110deg,
          #1746d1,
          #5424c9) !important;
      transform: translateY(-2px);
    }

    /* Information cards */
    .info-card,
    .feature-card,
    .notice-card {
      background: #ffffff !important;
      border: 1px solid #e0e5ff !important;
      border-radius: 14px !important;
    }

    /* Analytics */
    .stats-card {
      background: linear-gradient(135deg,
          #e5eaff,
          #f3eaff) !important;
      border: 1px solid #d8d9ff !important;
      border-radius: 14px;
    }

    .stats-card strong {
      color: #632bd0 !important;
    }

    /* Campus map */
    #map {
      border-top: 4px solid #5537d5 !important;
    }

    #interactiveMap {
      border: 2px solid #d9ddff;
      border-radius: 14px;
    }

    /* AI assistant */
    #aiAssistant {
      background: linear-gradient(145deg,
          #ffffff,
          #f0eaff) !important;
      border-top: 4px solid #7838df !important;
    }

    /* Welcome panel */
    .welcome {
      border-left: 5px solid #493cda !important;
      background: linear-gradient(110deg,
          #e8edff,
          #ffffff) !important;
    }

    /* Smooth section navigation */
    html {
      scroll-behavior: smooth;
    }


    /* =================================
   PREMIUM CAMPUS ANALYTICS
================================= */

    #analytics {
      background: linear-gradient(145deg, #ffffff, #f0edff) !important;
      border: 1px solid #d5d8ff !important;
      border-top: 5px solid #6536db !important;
      border-radius: 20px !important;
      padding: 22px !important;
      box-shadow: 0 10px 30px rgba(67, 56, 202, 0.13) !important;
    }

    #analytics h2 {
      color: #4338ca !important;
      font-size: 23px;
      font-weight: 800;
    }

    #analytics h3 {
      color: #5630bd !important;
      margin-top: 24px;
      font-weight: 800;
    }

    /* Statistics cards */

    #analytics .stats-grid {
      gap: 12px;
      margin: 18px 0;
    }

    #analytics .stats-card {
      background: linear-gradient(145deg, #315bea, #7040d8) !important;
      color: white !important;
      border: none !important;
      border-radius: 16px !important;
      padding: 18px 13px !important;
      box-shadow: 0 7px 18px rgba(79, 70, 229, 0.20);
      transition: 0.3s ease;
      min-width: 0;
    }

    #analytics .stats-card:nth-child(2) {
      background: linear-gradient(145deg, #5544d8, #8b45dc) !important;
    }

    #analytics .stats-card:nth-child(3) {
      background: linear-gradient(145deg, #7135cc, #a34de3) !important;
    }

    #analytics .stats-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 12px 24px rgba(79, 70, 229, 0.25);
    }

    #analytics .stats-card strong {
      color: #ffffff !important;
      font-size: 29px;
      font-weight: 900;
      overflow-wrap: anywhere;
    }

    #analytics .stats-card span {
      color: #eeeaff !important;
      font-size: 12px;
    }

    /* Popular destinations */

    #analytics #analyticsResults {
      background: #ffffff;
      border: 1px solid #e0e3ff;
      border-radius: 14px;
      padding: 10px 15px;
    }

    #analytics #analyticsResults li {
      padding: 13px 5px;
      border-bottom: 1px solid #e9eaff;
      color: #302c66;
      font-weight: 600;
      align-items: center;
    }

    #analytics #analyticsResults li:last-child {
      border-bottom: none;
    }

    #analytics #analyticsResults .pill {
      background: #e8eaff !important;
      color: #5935ce !important;
      border-radius: 20px;
      padding: 5px 10px;
    }

    /* Search chart */

    #analytics #analyticsChart {
      background: #ffffff !important;
      border: 1px solid #e0e3ff;
      border-radius: 15px;
      padding: 16px !important;
      gap: 18px !important;
      box-shadow: 0 5px 15px rgba(79, 70, 229, 0.07);
    }

    /* Chart labels */

    #analytics #analyticsChart>div>div:first-child {
      color: #4338ca;
      font-size: 13px;
      font-weight: 700;
    }

    /* Chart background bars */

    #analytics #analyticsChart>div>div:nth-child(2) {
      height: 12px !important;
      background: #e5e7ff !important;
      border-radius: 20px !important;
    }

    /* Gradient chart bars */

    #analytics #analyticsChart>div>div:nth-child(2)>div {
      background: linear-gradient(90deg,
          #2563eb,
          #7136db,
          #a855f7) !important;
      border-radius: 20px !important;
    }

    /* Reset button */

    #analytics button {
      background: linear-gradient(110deg,
          #2563eb,
          #7136db) !important;
      padding: 12px 20px;
      border-radius: 10px;
    }

    /* Responsive analytics */

    @media (max-width: 600px) {
      #analytics .stats-grid {
        grid-template-columns: 1fr;
      }

      #analytics .stats-card {
        padding: 16px;
      }
    }

    /* =================================
   PREMIUM AI ASSISTANT DESIGN
================================= */

    #aiAssistant {
      background: linear-gradient(145deg,
          #ffffff,
          #f0ebff,
          #e9efff) !important;

      border: 1px solid #c9c4ff !important;
      border-top: 5px solid #7136db !important;
      border-radius: 20px !important;
      padding: 20px !important;

      box-shadow: 0 10px 28px rgba(79, 70, 229, 0.15) !important;

      transition: 0.3s ease;
    }

    #aiAssistant h2 {
      color: #5125bd !important;
      font-size: 21px;
      font-weight: 800;
    }

    /* AI input field */
    #aiAssistant input {
      width: 100%;
      padding: 13px !important;
      border: 1px solid #c4b5fd !important;
      border-radius: 12px !important;
      background: #ffffff !important;
      color: #29205c !important;
      box-shadow: 0 3px 10px rgba(79, 70, 229, 0.06);
    }

    #aiAssistant input:focus {
      border-color: #7136db !important;
      box-shadow: 0 0 0 4px rgba(124, 58, 237, 0.12) !important;
    }

    /* AI suggestion buttons */
    #aiAssistant button {
      background: linear-gradient(110deg,
          #2563eb,
          #7136db) !important;

      color: white !important;
      border: none !important;
      border-radius: 10px !important;
      padding: 11px 14px !important;
      font-weight: 700 !important;

      box-shadow: 0 4px 12px rgba(79, 70, 229, 0.20);

      transition: 0.25s ease;
    }

    #aiAssistant button:hover {
      background: linear-gradient(110deg,
          #1746d1,
          #5424c9) !important;

      transform: translateY(-3px);
    }

    /* AI response area */
    #aiAssistant .ai-response,
    #aiAssistant #aiResponse {
      background: #ffffff !important;
      border-left: 4px solid #7136db !important;
      border-radius: 12px !important;
      padding: 14px !important;
      margin-top: 14px;
      color: #35266c !important;
      box-shadow: 0 4px 12px rgba(79, 70, 229, 0.08);
    }

    /* AI labels */
    #aiAssistant label {
      color: #39258c !important;
      font-weight: 700;
    }

    /* Smooth hover */
    #aiAssistant:hover {
      box-shadow: 0 14px 32px rgba(79, 70, 229, 0.20) !important;
    }

    /* Clickable Campus Facilities */
    #facilities .feature-card {
      cursor: pointer;
      position: relative;
      transition: all 0.25s ease;
    }

    #facilities .feature-card:hover {
      transform: translateY(-6px);
      border-color: #7c3aed !important;
      box-shadow: 0 10px 25px rgba(79, 70, 229, 0.2);
    }

    #facilities .feature-card:focus-visible {
      outline: 3px solid #7c3aed;
      outline-offset: 3px;
    }

    #facilities .pill {
      margin-top: 12px;
    }

    /* Interactive Notice Board */

    #notices .notice-card {
      background: linear-gradient(145deg, #ffffff, #f0edff);
      border: 1px solid #d9d5ff;
      border-radius: 15px;
      padding: 16px;
      transition: 0.3s ease;
    }

    #notices .notice-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 8px 20px rgba(79, 70, 229, 0.15);
    }

    #notices .notice-card summary {
      cursor: pointer;
      list-style: none;
    }

    #notices .notice-card summary::-webkit-details-marker {
      display: none;
    }

    #notices .notice-card h3 {
      color: #5125bd;
      margin: 12px 0;
    }

    #notices .notice-action {
      display: inline-block;
      margin-top: 12px;
      color: #5535d5;
      font-weight: 800;
    }

    #notices .notice-card[open] {
      border: 2px solid #7040dc;
    }

    #notices .notice-details {
      border-top: 1px solid #dedaff;
      margin-top: 14px;
      padding-top: 12px;
      color: #40376d;
      line-height: 1.7;
    }

    #notices .notice-details a {
      color: #5433d2;
      font-weight: 700;
      text-decoration: none;
    }

    /* AI Quick Suggestions */

    .ai-quick-suggestions {
      margin-top: 18px;
    }

    .ai-quick-suggestions p {
      color: #5125bd;
      font-weight: 800;
      margin-bottom: 12px;
    }

    .ai-quick-suggestions button {
      margin: 5px 4px;
      padding: 9px 13px !important;
      border-radius: 20px !important;
      font-size: 12px;
      background: linear-gradient(110deg, #315bea, #7938d9) !important;
    }


    .ai-quick-suggestions button:hover {
      transform: translateY(-3px);
      box-shadow: 0 6px 15px rgba(79, 70, 229, 0.25);
    }

    .ai-clear-btn {
      background: #fff !important;
      color: #6336c9 !important;
      border: 1px solid #6336c9 !important;
      margin-top: 12px;
      padding: 9px 16px !important;
      border-radius: 20px !important;
    }

    .ai-clear-btn:hover {
      background: #6336c9 !important;
      color: white !important;
    }

    .campus-illustration {
      margin-bottom: 18px;
      padding: 18px;
      border-radius: 16px;
      background: linear-gradient(135deg, #eef2ff, #f3e8ff);
      border: 1px solid #c4b5fd;
      box-shadow: 0 8px 22px rgba(76, 29, 149, 0.10);
    }

    .campus-illustration h3 {
      margin: 0 0 12px;
      color: #4c1d95;
    }

    .campus-illustration .campus-map-image {
      margin-top: 0;
      max-height: 420px;
      width: 100%;
      object-fit: contain;
      border-radius: 14px;
    }

    .campus-illustration .small {
      margin-top: 10px;
    }

    body.dark-mode .campus-illustration {
      background: linear-gradient(135deg, #30234b, #241d35);
      border-color: #6d28d9;
    }

    body.dark-mode .campus-illustration h3 {
      color: #c4b5fd;
    }

    /* =========================================
   STYLE 4 - MODERN 3D CAMPUS DASHBOARD
========================================= */

    :root {
      --primary: #1677c8 !important;
      --primary-dark: #105a9b !important;
      --primary-light: #e8f4ff !important;
      --accent: #48a9e6 !important;
      --background: #f1f7fc !important;
      --surface: #ffffff !important;
      --text: #19324a !important;
      --muted: #647b90 !important;
      --border: #dceaf5 !important;
      --shadow: 0 10px 28px rgba(35, 100, 150, 0.10) !important;
    }

    /* Page background */
    body {
      background: linear-gradient(135deg, #f1f7fc, #eaf4fb) !important;
      color: #19324a !important;
      font-family: "Segoe UI", Arial, sans-serif !important;
    }

    /* Header */
    header {
      background: linear-gradient(120deg, #105a9b, #1677c8, #48a9e6) !important;
      border-radius: 0 0 28px 28px !important;
      padding: 42px 20px !important;
      box-shadow: 0 12px 30px rgba(22, 119, 200, 0.22) !important;
    }

    /* Navigation */
    nav {
      background: rgba(255, 255, 255, 0.96) !important;
      box-shadow: 0 5px 18px rgba(35, 100, 150, 0.08) !important;
      border-bottom: 1px solid #dceaf5 !important;
    }

    nav a {
      color: #1769a8 !important;
      border-radius: 22px !important;
      transition: all .25s ease;
    }

    nav a:hover {
      background: #e5f3ff !important;
      transform: translateY(-2px);
    }

    /* Main welcome section */
    .welcome {
      background: linear-gradient(120deg, #dff1ff, #ffffff) !important;
      border: 1px solid #cfe7f8 !important;
      border-left: 6px solid #258bd0 !important;
      border-radius: 22px !important;
      box-shadow: 0 12px 28px rgba(35, 100, 150, 0.10) !important;
    }

    /* Dashboard panels */
    .panel {
      background: #ffffff !important;
      border: 1px solid #deebf5 !important;
      border-radius: 20px !important;
      box-shadow: 0 8px 24px rgba(35, 100, 150, 0.09) !important;
      transition: transform .25s ease, box-shadow .25s ease;
    }

    .panel:hover {
      box-shadow: 0 13px 30px rgba(35, 100, 150, 0.14) !important;
    }

    .panel h2,
    .welcome h2 {
      color: #1769a8 !important;
      font-weight: 800 !important;
    }

    /* Information and facility cards */
    .info-card,
    .feature-card,
    .notice-card {
      background: linear-gradient(145deg, #ffffff, #f4faff) !important;
      border: 1px solid #dceaf5 !important;
      border-radius: 17px !important;
      box-shadow: 0 5px 15px rgba(35, 100, 150, 0.06);
      transition: all .25s ease;
    }

    .info-card:hover,
    .feature-card:hover,
    .notice-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 10px 22px rgba(35, 100, 150, 0.13);
    }

    /* Facility icons */
    .feature-card .emoji {
      font-size: 34px;
      margin-bottom: 8px;
    }

    /* Buttons */
    button,
    .button-link {
      background: linear-gradient(115deg, #1677c8, #39a0df) !important;
      color: #ffffff !important;
      border: none !important;
      border-radius: 12px !important;
      box-shadow: 0 5px 13px rgba(22, 119, 200, 0.18);
      transition: all .25s ease;
    }

    button:hover,
    .button-link:hover {
      background: linear-gradient(115deg, #105a9b, #1677c8) !important;
      transform: translateY(-3px);
      box-shadow: 0 9px 19px rgba(22, 119, 200, 0.25);
    }

    button.secondary {
      background: #e8f4ff !important;
      color: #1769a8 !important;
    }

    button.ghost {
      background: #ffffff !important;
      color: #1769a8 !important;
      border: 1px solid #cfe2f1 !important;
    }

    /* Input fields */
    input,
    select,
    textarea {
      background: #ffffff !important;
      color: #19324a !important;
      border: 1px solid #cfe2f1 !important;
      border-radius: 12px !important;
    }

    input:focus,
    select:focus,
    textarea:focus {
      border-color: #39a0df !important;
      box-shadow: 0 0 0 4px rgba(57, 160, 223, 0.13) !important;
    }

    /* Campus map */
    #map {
      background: #ffffff !important;
      border-top: 5px solid #258bd0 !important;
      border-radius: 22px !important;
    }

    #interactiveMap {
      border: 3px solid #e1f0fa !important;
      border-radius: 17px !important;
      box-shadow: 0 8px 22px rgba(35, 100, 150, 0.12) !important;
    }

    /* AI assistant */
    #aiAssistant {
      background: linear-gradient(145deg, #ffffff, #eaf6ff) !important;
      border: 1px solid #cfe7f8 !important;
      border-top: 5px solid #258bd0 !important;
      border-radius: 22px !important;
    }

    #aiAssistant h2 {
      color: #1769a8 !important;
    }

    #aiResult {
      background: #f0f8ff !important;
      color: #19324a !important;
      border-left: 4px solid #258bd0 !important;
      border-radius: 13px !important;
    }

    /* Analytics cards */
    #analytics .stats-card {
      background: linear-gradient(145deg, #1677c8, #48a9e6) !important;
      border: none !important;
      border-radius: 17px !important;
      box-shadow: 0 8px 18px rgba(22, 119, 200, 0.19);
    }

    #analytics .stats-card strong,
    #analytics .stats-card span {
      color: #ffffff !important;
    }

    /* Map legend */
    .map-legend {
      background: #edf7ff !important;
      border: 1px solid #d5e9f7 !important;
      border-radius: 14px !important;
    }

    /* Status messages */
    .status {
      background: #eaf5ff !important;
      color: #19324a !important;
      border-radius: 12px !important;
    }

    /* Footer */
    footer {
      background: linear-gradient(120deg, #105a9b, #1677c8) !important;
      border-radius: 24px 24px 0 0;
    }

    /* Mobile adjustments */
    @media (max-width: 760px) {
      header {
        padding: 30px 15px !important;
      }

      .panel {
        border-radius: 17px !important;
        padding: 17px !important;
      }

      #interactiveMap {
        height: 360px !important;
      }
    }

    /* Dark mode support */
    body.dark-mode {
      --background: #142435 !important;
      --surface: #20364a !important;
      --text: #edf6ff !important;
      --muted: #b7cadb !important;
      --border: #38536b !important;
      --primary-light: #29455f !important;
      --shadow: 0 10px 25px rgba(0, 0, 0, .25) !important;
    }

    body.dark-mode .panel,
    body.dark-mode .info-card,
    body.dark-mode .feature-card,
    body.dark-mode .notice-card {
      background: #20364a !important;
      color: #edf6ff !important;
      border-color: #38536b !important;
    }

    body.dark-mode .panel h2,
    body.dark-mode .panel h3,
    body.dark-mode .feature-card h3 {
      color: #8bcaff !important;
    }

    body.dark-mode input,
    body.dark-mode select,
    body.dark-mode textarea {
      background: #20364a !important;
      color: #edf6ff !important;
      border-color: #48647c !important;
    }

    /* ===== COMPLETE DARK MODE FIX ===== */

    body.dark-mode {
      --background: #111827;
      --surface: #1e293b;
      --text: #f1f5f9;
      --muted: #cbd5e1;
      --border: #334155;
      --primary-light: #312e81;
      --shadow: 0 8px 25px rgba(0, 0, 0, 0.35);

      background: #111827 !important;
      color: #f1f5f9 !important;
    }

    body.dark-mode header,
    body.dark-mode nav,
    body.dark-mode .panel,
    body.dark-mode .card,
    body.dark-mode .stats-card,
    body.dark-mode .info-card,
    body.dark-mode .facility-card,
    body.dark-mode .welcome,
    body.dark-mode .campus-info,
    body.dark-mode .quick-access,
    body.dark-mode .analytics-card,
    body.dark-mode .notice-card,
    body.dark-mode .feedback-card {
      background: #1e293b !important;
      color: #f1f5f9 !important;
      border-color: #334155 !important;
    }

    body.dark-mode h1,
    body.dark-mode h2,
    body.dark-mode h3,
    body.dark-mode h4,
    body.dark-mode p,
    body.dark-mode span,
    body.dark-mode label,
    body.dark-mode strong {
      color: #f1f5f9;
    }

    body.dark-mode input,
    body.dark-mode select,
    body.dark-mode textarea {
      background: #0f172a !important;
      color: #f1f5f9 !important;
      border: 1px solid #475569 !important;
    }

    body.dark-mode input::placeholder,
    body.dark-mode textarea::placeholder {
      color: #94a3b8 !important;
    }

    body.dark-mode button {
      color: #ffffff;
    }

    body.dark-mode .small,
    body.dark-mode .muted {
      color: #cbd5e1 !important;
    }

    body.dark-mode .campus-illustration,
    body.dark-mode .route-guidance,
    body.dark-mode .ai-result,
    body.dark-mode .result-card {
      background: #273449 !important;
      color: #f1f5f9 !important;
      border-color: #475569 !important;
    }

    body.dark-mode footer {
      background: #0f172a !important;
      color: #f1f5f9 !important;
    }

    /* AI Assistant response styling */

    #aiAssistant #aiMessage {
      display: block;
      background: linear-gradient(135deg, #ffffff, #f3edff) !important;
      color: #35266c !important;
      border-left: 5px solid #7136db !important;
      border-radius: 12px !important;
      padding: 16px !important;
      margin-top: 15px !important;
      min-height: 25px;
      line-height: 1.6;
      box-shadow: 0 4px 14px rgba(79, 70, 229, 0.10);
    }

    /* MULTI-COLLEGE EXPLORER */

    .college-grid {
      display: grid;
      grid-template-columns:
        repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
      margin-top: 20px;
    }

    .college-card {
      background: linear-gradient(145deg, #ffffff, #edf6ff) !important;
      border: 1px solid #cfe2f5 !important;
      border-radius: 17px !important;
      padding: 20px !important;
      box-shadow: 0 6px 18px rgba(35, 100, 150, .09);
      transition: .25s ease;
    }

    .college-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 12px 25px rgba(35, 100, 150, .16);
    }

    .college-card h3 {
      color: #1769a8 !important;
      margin: 14px 0 8px;
    }

    .college-card p {
      color: #647b90 !important;
      font-size: 14px;
      min-height: 42px;
    }

    .college-card a {
      display: inline-block;
      margin-top: 12px;
      color: #3155d9 !important;
      font-weight: 700;
      font-size: 13px;
    }

    .college-card a:hover {
      color: #7c3aed !important;
    }

    body.dark-mode .college-card {
      background: #20364a !important;
      border-color: #38536b !important;
    }

    body.dark-mode .college-card p {
      color: #cbd5e1 !important;
    }

    /* INTERACTIVE COLLEGE SELECTOR */

    #collegeSelector {
      width: 100%;
      max-width: 550px;
      padding: 14px;
      margin: 12px 0 18px;
      border: 1px solid #b9c9ef;
      border-radius: 12px;
      background: #f5f7ff;
      color: #263b70;
      font-size: 15px;
      font-weight: 600;
    }

    .college-selection-result {
      padding: 20px;
      border-radius: 15px;
      background: linear-gradient(135deg, #eef4ff, #f3edff);
      border: 1px solid #d5dcfa;
    }

    .college-selection-result h3 {
      color: #3155b8;
      margin-bottom: 8px;
    }

    .college-selection-result p {
      color: #53647e;
      margin-bottom: 12px;
    }

    .college-selection-result a {
      color: #6841c6;
      font-weight: 700;
      text-decoration: none;
    }

    body.dark-mode #collegeSelector {
      background: #20364a;
      color: #ffffff;
      border-color: #526b88;
    }

    body.dark-mode .college-selection-result {
      background: #20364a;
      border-color: #526b88;
    }

    body.dark-mode .college-selection-result p {
      color: #d1dbea;
    }
  </style>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <script src="https://unpkg.com/html5-qrcode"></script>
  <link rel="manifest" href="./manifest.json">
<meta name="theme-color" content="#6d28d9">
</head>

<body>

  <header>
    <div class="header-actions">
      <button type="button" id="darkModeButton" onclick="toggleDarkMode()">🌙 Dark Mode</button>
    </div>

    <h1>🎓 Smart Campus Navigation</h1>
    <p>IIMT University, Meerut</p>
    <p>Explore Your Campus • Find Your Destination • Navigate Easily</p>
  </header>

  <nav>
    <a href="#colleges">Explore Colleges</a>
    <a href="#search">Search</a>
    <a href="#map">Campus Map</a>
    <a href="#aiAssistant">AI Assistant</a>
    <a href="#analytics">Analytics</a>
    <a href="#facilities">Facilities</a>
    <a href="#notices">Notice Board</a>
    <a href="#feedback">Feedback</a>
  </nav>

  <main class="container">

    <section class="welcome">
      <h2>Welcome to IIMT University</h2>
      <p>
        Find campus buildings, view routes, discover facilities,
        and get AI-based destination suggestions from one place.
      </p>

    </section>
    <!-- LIVE CAMPUS CLOCK -->
    <section class="panel" id="campusClock">
      <h2>🕒 Campus Live Time</h2>
      <h3 id="liveClock">Loading...</h3>
      <p id="liveDate"></p>
    </section>
    <!-- CAMPUS INFORMATION PANEL -->
    <section class="panel" id="campusInfo">
      <h2>🏫 Campus Information</h2>

      <div class="three-column">
        <div class="info-card">
          <h3>🎓 University</h3>
          <p>IIMT University</p>
        </div>

        <div class="info-card">
          <h3>📍 Location</h3>
          <p>Meerut, Uttar Pradesh</p>
        </div>

        <div class="info-card">
          <h3>🗺️ Navigation</h3>
          <p>Interactive Campus Map</p>
        </div>
      </div>
    </section>

    <!-- MULTI-COLLEGE EXPLORER -->
    <section class="panel" id="colleges">

      <h2>🏫 Explore Colleges Around Meerut</h2>

      <p class="muted">
        Discover different educational institutions
        and explore their campus locations.
      </p>

      <div class="college-grid">

        <div class="college-card">
          <span class="pill">Currently Integrated</span>
          <h3>IIMT University</h3>
          <p>O Pocket, Ganga Nagar, Meerut</p>
          <a target="_blank" rel="noopener"
            href="https://www.google.com/maps/search/?api=1&query=IIMT+University+Meerut">
            📍 Open Campus Location ↗
          </a>
        </div>

        <div class="college-card">
          <span class="pill">College 02</span>
          <h3>MIET</h3>
          <p>NH-58, Baghpat Bypass Road, Meerut</p>
          <a target="_blank" rel="noopener"
            href="https://www.google.com/maps/search/?api=1&query=Meerut+Institute+of+Engineering+and+Technology">
            📍 Open Campus Location ↗
          </a>
        </div>

        <div class="college-card">
          <span class="pill">College 03</span>
          <h3>Subharti University</h3>
          <p>Subhartipuram, NH-58, Meerut</p>
          <a target="_blank" rel="noopener"
            href="https://www.google.com/maps/search/?api=1&query=Swami+Vivekanand+Subharti+University+Meerut">
            📍 Open Campus Location ↗
          </a>
        </div>

        <div class="college-card">
          <span class="pill">College 04</span>
          <h3>Shobhit University</h3>
          <p>Modipuram, Meerut</p>
          <a target="_blank" rel="noopener"
            href="https://www.google.com/maps/search/?api=1&query=Shobhit+University+Meerut">
            📍 Open Campus Location ↗
          </a>
        </div>

        <div class="college-card">
          <span class="pill">College 05</span>
          <h3>CCS University</h3>
          <p>Ramgarhi, Meerut</p>
          <a target="_blank" rel="noopener"
            href="https://www.google.com/maps/search/?api=1&query=Chaudhary+Charan+Singh+University+Meerut">
            📍 Open Campus Location ↗
          </a>
        </div>

      </div>

      <p class="small">
        Note: IIMT has the existing interactive campus navigation.
        Detailed internal maps for the other colleges will be
        integrated in the next development stage.
      </p>

    </section>

    <!-- QUICK CAMPUS DESTINATIONS -->

    <!-- COLLEGE SELECTION PANEL -->
    <section class="panel" id="collegeSelectorPanel">
      <h2>🎓 Select Your College</h2>
      <p class="muted">Choose a college to view its location.</p>

      <select id="collegeSelector" onchange="selectCollege()">
        <option value="iimt">IIMT University</option>
        <option value="miet">MIET</option>
        <option value="subharti">Swami Vivekanand Subharti University</option>
        <option value="shobhit">Shobhit University</option>
        <option value="ccsu">CCS University</option>
      </select>

      <div class="college-selection-result">
        <h3 id="selectedCollegeName">IIMT University</h3>
        <p id="selectedCollegeAddress">
          O Pocket, Ganga Nagar, Meerut, Uttar Pradesh 250001
        </p>
        <a id="selectedCollegeMap" href="https://www.google.com/maps/search/?api=1&query=IIMT+University+Meerut"
          target="_blank" rel="noopener noreferrer">
          📍 Open Selected College in Google Maps
        </a>
      </div>
    </section>

    <section class="panel" id="quickAccess">

      <h2>⚡ Quick Campus Access</h2>

      <p class="muted">
        Select any destination to view its location and route instantly.
      </p>

      <div class="three-column">

        <button class="secondary" style="width:100%" onclick="showRoute('Central Library')">
          📚 Central Library
        </button>

        <button class="secondary" style="width:100%" onclick="showRoute('Pharmacy')">
          💊 Pharmacy
        </button>

        <button class="secondary" style="width:100%" onclick="showRoute('College Canteen')">
          🍽️ College Canteen
        </button>

        <button class="secondary" style="width:100%" onclick="showRoute('CSE Department')">
          💻 CSE Department
        </button>

        <button class="secondary" style="width:100%" onclick="showRoute('MBA Department')">
          🏢 MBA Department
        </button>

        <button class="secondary" style="width:100%" onclick="showRoute('Admin Office')">
          🏛️ Admin Office
        </button>

      </div>



    </section>
    <!-- DESTINATION SEARCH -->
    <section class="panel" id="search">
      <h2>🔎 Find a Campus Destination</h2>

      <div class="search-grid">
        <div>
          <label for="destinationSearch">Search for a building</label>
          <input id="destinationSearch" type="text" placeholder="Try Library, Pharmacy, Canteen..." autocomplete="off">
        </div>

        <div>
          <label for="destination">Choose destination</label>
          <select id="destination">
            <option value="">Select a destination</option>
          </select>
        </div>

        <div>
          <button type="button" onclick="searchDestination()">
            Find Destination
          </button>
        </div>
      </div>

      <div class="button-row">
        <button class="secondary" type="button" onclick="startVoiceSearch()">
          🎙️ Voice Search
        </button>

        <button class="ghost" type="button" onclick="clearSearch()">
          Clear
        </button>
      </div>

      <div id="message" class="status">
        IIMT University map is ready. Select a destination to begin.
      </div>

      <div class="two-column" style="margin-top:15px">
        <div class="info-card">
          <h3>📏 Route Distance</h3>
          <p id="distanceResult">Distance will appear here.</p>
        </div>

        <div class="info-card">
          <h3>⏱️ Estimated Travel Time</h3>
          <p id="timeResult">Travel time will appear here.</p>
        </div>
      </div>
    </section>
    <!-- STEP-BY-STEP ROUTE GUIDANCE -->
    <div class="info-card" id="routeGuidance" style="margin-top:15px;">
      <h3>🧭 Step-by-Step Route Guidance</h3>
      <p id="routeInstructions">
        Select a campus destination to view route directions.
      </p>
      <ol id="routeSteps">
        <li>Your route instructions will appear here.</li>
      </ol>
    </div>
    <!-- CAMPUS MAP -->
    <section class="panel" id="map">
      <h2>🗺️ IIMT University Campus Map</h2>

      <div id="interactiveMap"></div>
      <button type="button" class="secondary" style="margin-top:12px;"
        onclick="campusMap.setView([29.0000601, 77.7612839], 17)">
        🏠 Reset Campus Map
      </button>
      <button type="button" class="secondary" style="margin-top:12px;" onclick="clearRoute()">
        🧹 Clear Route
      </button>
      <!-- MAP LEGEND -->
      <div class="map-legend">
        <strong>📍 Map Legend</strong>
        <span><i class="legend-dot library-dot"></i> Library</span>
        <span><i class="legend-dot pharmacy-dot"></i> Pharmacy</span>
        <span><i class="legend-dot canteen-dot"></i> Canteen</span>
        <span><i class="legend-dot department-dot"></i> Departments</span>
        <span><i class="legend-dot selected-dot"></i> Selected Destination</span>
      </div>

      <p class="map-note">
        Map data and route services require an internet connection.
        The route is an approximate road route.
      </p>

      <div class="button-row">
        <a class="button-link" href="https://www.google.com/maps/search/?api=1&query=IIMT%20University%20Meerut"
          target="_blank" rel="noopener noreferrer">
          Open IIMT University in Google Maps
        </a>

        <button type="button" class="secondary" onclick="resetMap()">
          Reset Map
        </button>
      </div>
    </section>

    <!-- SMART BUILDING INFORMATION -->
    <section class="panel" id="buildingInfo">

      <h2>🏢 Smart Building Information</h2>

      <p class="muted">
        Select a campus destination to view its information.
      </p>

      <div class="feature-card" id="buildingInfoCard">

        <div class="emoji">🏫</div>

        <h3 id="buildingName">Campus Information</h3>

        <p id="buildingDescription">
          Building details will appear here when you select a destination.
        </p>

        <p>
          <strong>Category:</strong>
          <span id="buildingCategory">Not selected</span>
        </p>

        <p>
          <strong>Location:</strong>
          <span id="buildingLocation">Select a destination to view its location.</span>
        </p>

      </div>

    </section>


    <!-- SMART CAMPUS EMERGENCY ASSISTANCE -->
    <section class="panel" id="emergencyAssistance">

      <h2>🚨 Smart Campus Emergency Assistance</h2>

      <p class="muted">
        Quick access to emergency services at IIMT University.
      </p>

      <div class="feature-card">
        <div class="emoji">🏥</div>
        <h3>Campus Emergency / Health Centre</h3>
        <p>For on-campus medical assistance and emergencies.</p>
        <a href="tel:+911212793500">📞 Call 0121-2793500</a>
      </div>

      <div class="feature-card">
        <div class="emoji">🚑</div>
        <h3>National Ambulance</h3>
        <p>Call for ambulance assistance.</p>
        <a href="tel:108">📞 Call 108</a>
      </div>

      <div class="feature-card">
        <div class="emoji">🆘</div>
        <h3>National Emergency</h3>
        <p>For urgent police, fire or medical emergencies.</p>
        <a href="tel:112">📞 Call 112</a>
      </div>

    </section>

    <!-- AI DESTINATION ASSISTANT -->
    <section class="panel" id="aiAssistant">
      <h2>🤖 AI Destination Assistant</h2>

      <p class="muted">
        Tell the assistant what you need. It will suggest a campus destination.
      </p>

      <label for="aiQuery">What are you looking for?</label>

      <input id="aiQuery" type="text" placeholder="Example: I want a quiet place to study">

      <div class="ai-quick-suggestions">
        <p><strong>✨ Quick Suggestions</strong></p>

        <button type="button" onclick="useAIPrompt('I want a quiet place to study')">
          📚 Study
        </button>

        <button type="button" onclick="useAIPrompt('I need medicine')">
          💊 Medicine
        </button>

        <button type="button" onclick="useAIPrompt('I am hungry')">
          🍽️ Food
        </button>

        <button type="button" onclick="useAIPrompt('I want to visit the CSE department')">
          💻 CSE
        </button>

        <button type="button" onclick="useAIPrompt('I need the administrative office')">
          🏢 Admin
        </button>
      </div>
      <button type="button" class="ai-clear-btn" onclick="clearAI()">
        🗑️ Clear Chat
      </button>
      <div class="button-row" style="margin-top:12px;">
        <button type="button" class="secondary"
          onclick="document.getElementById('aiQuery').value='I want a quiet place to study'; askAIAssistant();">
          📚 Find a Study Place
        </button>


        <button type="button" class="secondary"
          onclick="document.getElementById('aiQuery').value='I am hungry and want food'; askAIAssistant();">
          🍽️ Find Food
        </button>
      </div>
      <div class="button-row">
        <button type="button" onclick="askAIAssistant()">
          Get AI Suggestion
        </button>
      </div>


      <div id="aiResult" class="status">
        Your AI recommendation will appear here.
      </div>
    </section>



    <!-- RECENT DESTINATIONS -->
    <section class="panel" id="recent">
      <h2>🕘 Recent Destinations</h2>

      <p class="muted">
        Your recently searched campus locations will appear here.
      </p>

      <ul id="recentDestinations" class="list-clean">
        <li>No recent destinations yet.</li>
      </ul>

      <div class="button-row">
        <button type="button" class="secondary" onclick="clearRecentDestinations()">
          Clear Recent History
        </button>
      </div>
    </section>

    <!-- ANALYTICS DASHBOARD -->
    <section class="panel" id="analytics">
      <h2>📊 Campus Data Analytics</h2>

      <p class="muted">
        View destination search activity on this browser.
      </p>

      <div class="stats-grid">
        <div class="stats-card">
          <strong id="totalSearches">0</strong>
          <span>Total Searches</span>
        </div>

        <div class="stats-card">
          <strong id="uniqueDestinations">0</strong>
          <span>Unique Destinations</span>
        </div>

        <div class="stats-card">
          <strong id="topDestination">—</strong>
          <span>Most Popular Destination</span>
        </div>
      </div>
      <div class="stats-card">
        <strong id="totalBuildings">0</strong>
        <span>Available Campus Locations</span>
      </div>
      <h3>Popular Destinations</h3>

      <ul id="analyticsResults" class="list-clean">
        <li>No analytics data available yet.</li>
      </ul>
      <h3>📈 Destination Search Chart</h3>

      <div id="analyticsChart" style="display:flex;flex-direction:column;gap:14px;margin:18px 0;">
        <p class="muted">Search destinations to generate your chart.</p>
      </div>
      <div class="button-row">
        <button type="button" class="secondary" onclick="resetAnalytics()">
          Reset Analytics
        </button>
      </div>
    </section>


    <!-- CAMPUS FACILITIES -->
    <section class="panel" id="facilities">
      <h2>🏫 Campus Facilities</h2>
      <p class="muted">Select a facility to explore its campus location.</p>

      <div class="three-column">

        <div class="feature-card" role="button" tabindex="0" onclick="showRoute('Central Library')">
          <div class="emoji">📚</div>
          <h3>Central Library</h3>
          <p>Books, study resources and a quiet learning environment.</p>
          <span class="pill">View Location →</span>
        </div>



        <div class="feature-card" role="button" tabindex="0" onclick="showRoute('College Canteen')">
          <div class="emoji">🍽️</div>
          <h3>College Canteen</h3>
          <p>Find food and refreshments on campus.</p>
          <span class="pill">View Location →</span>
        </div>

        <div class="feature-card" role="button" tabindex="0" onclick="showRoute('CSE Department')">
          <div class="emoji">💻</div>
          <h3>Computer Science</h3>
          <p>Explore the CSE and IT department building.</p>
          <span class="pill">View Location →</span>
        </div>

        <div class="feature-card" role="button" tabindex="0" onclick="showRoute('Law Department')">
          <div class="emoji">⚖️</div>
          <h3>Law Department</h3>
          <p>Find the Law Department building.</p>
          <span class="pill">View Location →</span>
        </div>

        <div class="feature-card" role="button" tabindex="0" onclick="showRoute('Admin Office')">
          <div class="emoji">🏢</div>
          <h3>Administrative Office</h3>
          <p>Locate the university administrative office.</p>
          <span class="pill">View Location →</span>
        </div>

      </div>
    </section>

    <!-- INTERACTIVE CAMPUS NOTICE BOARD -->
    <section class="panel" id="notices">

      <h2>📢 Campus Notice Board</h2>

      <p class="small">
        Important campus information and project updates.
        Click a notice to view details.
      </p>

      <div class="two-column">

        <details class="notice-card">
          <summary>
            <span class="pill">📚 Campus Information</span>
            <h3>Explore Campus Facilities</h3>
            <p>Discover important campus destinations.</p>
            <span class="notice-action">View Details ↓</span>
          </summary>
          <div class="notice-details">
            <p>Use Smart Campus Navigation to explore:</p>
            <ul>
              <li>Central Library</li>
              <li>College Canteen</li>
              <li>Academic Departments</li>
            </ul>
          </div>
        </details>

        <details class="notice-card">
          <summary>
            <span class="pill">🤖 AI Update</span>
            <h3>AI Destination Assistant</h3>
            <p>Get destination suggestions using AI.</p>
            <span class="notice-action">View Details ↓</span>
          </summary>
          <div class="notice-details">
            <p>Ask the AI Assistant for help finding a destination.</p>
            <p>Example: "I need a quiet place to study."</p>
            <a href="#aiAssistant">Open AI Assistant →</a>
          </div>
        </details>

        <details class="notice-card">
          <summary>
            <span class="pill">🗺️ Navigation</span>
            <h3>Campus Route Assistance</h3>
            <p>Find your selected campus destination.</p>
            <span class="notice-action">View Details ↓</span>
          </summary>
          <div class="notice-details">
            <p>Search for a building, select your destination and view its location on the interactive map.</p>
            <a href="#map">Explore Campus Map →</a>
          </div>
        </details>

      </div>

      <p class="small">
        Note: These are sample project notices, not official
        IIMT University announcements.
      </p>

    </section>



    <!-- FEEDBACK -->
    <section class="panel" id="feedback">
      <h2>💬 Student Feedback</h2>

      <p class="muted">
        Share your experience with Smart Campus Navigation.
      </p>
      <input type="text" id="facilitySearch" placeholder="🔍 Search Library, Canteen..." oninput="filterFacilities()">
      <button type="button" onclick="clearFacilitySearch()">
        ✖ Clear Search
      </button>
      <form id="feedbackForm">
        <label for="studentName">Your Name</label>
        <input id="studentName" type="text" placeholder="Enter your name" required>

        <label for="studentFeedback" style="margin-top:12px">
          Your Feedback
        </label>
        <textarea id="studentFeedback" placeholder="Write your feedback here..." required></textarea>

        <div class="button-row">
          <button type="submit">Submit Feedback</button>
        </div>
      </form>

      <div id="feedbackMessage" class="status hidden"></div>
    </section>

    <!-- PROJECT INFORMATION -->
    <section class="panel">
      <h2>🎓 About This Project</h2>

      <p>
        Smart Campus Navigation is designed to help students and visitors
        find important locations at IIMT University, Meerut.
      </p>

      <p><strong>Developed by:</strong> Sakshi and Nikhil Sharma</p>
      <p><strong>Project:</strong> Final Year Major Project</p>
    </section>


  </main>

  <script>

    // ==========================================
    // CAMPUS MAP INITIALIZATION
    // ==========================================

    // IIMT University starting location
    const origin = [28.999129, 77.761894];

    // Selected navigation starting point
    let selectedStart = origin;
    let startMarker = null;

    let campusMap = null;
    let routeLayer = null;
    let destinationMarker = null;

    const campusLocations = {
      // Existing locations
      "Central Library": [28.9981251, 77.7630444],
      "CSE Department": [28.99984, 77.7610625],
      "IT Department": [28.99984, 77.7610625],
      "Pharmacy": [28.9993578, 77.7623694],
      "Electrical Department": [28.99984, 77.7610625],
      "Mechanical Department": [28.99984, 77.7610625],
      "Civil Department": [28.99984, 77.7610625],
      "Law Department": [28.99984, 77.7610625],
      "Admin Office": [28.99984, 77.7610625],
      "MBA Department": [28.9983832, 77.7623877],
      "BCA Department": [28.9983832, 77.7623877],
      "MCA Department": [28.9983832, 77.7623877],
      "College Canteen": [28.999333, 77.761833],

    };


    // ==========================================
    // SMART BUILDING INFORMATION
    // ==========================================

    const buildingDetails = {
      "Central Library": {
        category: "Academic Facility",
        description: "A place for students to read, study and access learning resources."
      },
      "CSE Department": {
        category: "Academic Department",
        description: "Department for Computer Science and Engineering students."
      },
      "IT Department": {
        category: "Academic Department",
        description: "Department for Information Technology students."
      },
      "Electrical Department": {
        category: "Academic Department",
        description: "Department for Electrical Engineering students."
      },
      "Mechanical Department": {
        category: "Academic Department",
        description: "Department for Mechanical Engineering students."
      },
      "Civil Department": {
        category: "Academic Department",
        description: "Department for Civil Engineering students."
      },
      "Law Department": {
        category: "Academic Department",
        description: "Academic department for law students."
      },
      "Admin Office": {
        category: "Administrative Office",
        description: "Contact the administration for university-related assistance."
      },
      "MBA Department": {
        category: "Academic Department",
        description: "Department for Master of Business Administration students."
      },
      "BCA Department": {
        category: "Academic Department",
        description: "Department for Bachelor of Computer Applications students."
      },
      "MCA Department": {
        category: "Academic Department",
        description: "Department for Master of Computer Applications students."
      },
      "College Canteen": {
        category: "Food Facility",
        description: "Campus location for food, snacks and refreshments."
      }
    };

    function showBuildingInfo(name) {
      const details = buildingDetails[name];

      if (!details) return;

      document.getElementById("buildingName").textContent = name;

      document.getElementById("buildingDescription").textContent =
        details.description;

      document.getElementById("buildingCategory").textContent =
        details.category;

      document.getElementById("buildingLocation").textContent =
        "IIMT University, Meerut";
    }

    function populateDestinations() {
      const dropdown = document.getElementById("destination");

      dropdown.innerHTML = '<option value="">Select a destination</option>';

      Object.keys(campusLocations).forEach(function (name) {
        const option = document.createElement("option");
        option.value = name;
        option.textContent = name;
        dropdown.appendChild(option);
      });
    }

    function initializeMap() {
      if (campusMap) return;

      const mapElement = document.getElementById("interactiveMap");

      if (!mapElement || typeof L === "undefined") {
        console.error("Map container or Leaflet library is missing.");
        return;
      }


      campusMap = L.map("interactiveMap").setView(origin, 16);

      // Satellite map layer

      L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
        maxZoom: 19,
        attribution: "&copy; OpenStreetMap contributors"
      }).addTo(campusMap);


      // Main front gate starting marker
      L.marker(origin)
        .addTo(campusMap)
        .bindPopup("<b>IIMT University</b><br>Main Front Gate");

      // Group buildings that share the same coordinates
      const groupedLocations = {};

      Object.entries(campusLocations).forEach(function (entry) {
        const name = entry[0];
        const coords = entry[1];
        const key = coords.join(",");

        if (!groupedLocations[key]) {
          groupedLocations[key] = {
            coords: coords,
            names: []
          };
        }

        groupedLocations[key].names.push(name);
      });

      // Add attractive custom campus markers
      Object.values(groupedLocations).forEach(function (location) {

        const names = location.names;

        let emoji = "🏢";

        if (names.some(name => name.includes("Library"))) {
          emoji = "📚";

        } else if (names.some(name => name.includes("Canteen"))) {
          emoji = "🍽️";
        } else if (names.some(name => name.includes("Admin"))) {
          emoji = "🏛️";
        }

        const customIcon = L.divIcon({
          className: "custom-campus-marker",
          html: `
      <div style="
        width: 38px;
        height: 38px;
        background: linear-gradient(135deg, #7c3aed, #a78bfa);
        border: 3px solid white;
        border-radius: 50% 50% 50% 0;
        transform: rotate(-45deg);
        display: flex;
        align-items: center;
        justify-content: center;
        box-shadow: 0 3px 10px rgba(0,0,0,0.25);
      ">
        <span style="transform: rotate(45deg); font-size: 18px;">
          ${emoji}
        </span>
      </div>
    `,
          iconSize: [38, 38],
          iconAnchor: [19, 38],
          popupAnchor: [0, -36]
        });

        L.marker(location.coords, {
          icon: customIcon
        })
          .addTo(campusMap)
          .bindPopup(
            "<b>📍 Campus Buildings</b><br>" +
            names.join("<br>")
          );
      });

      setTimeout(function () {
        campusMap.invalidateSize(true);
      }, 500);

      console.log("Campus map initialized successfully.");
    }

    // Find a building from the search box

    function searchDestination() {
      const input = document.getElementById("destinationSearch");
      const dropdown = document.getElementById("destination");

      const query = input.value.trim().toLowerCase();

      if (!query) {
        showMessage("Please enter or select a destination.", "error");
        return;
      }

      const destinationAliases = {
        "mba": "MBA Department",
        "bca": "BCA Department",
        "mca": "MCA Department"
      };

      const normalizedQuery = destinationAliases[query] || query;

      const matchedName = Object.keys(campusLocations).find(function (name) {
        return name.toLowerCase() === normalizedQuery.toLowerCase();
      }) || Object.keys(campusLocations).find(function (name) {
        return name.toLowerCase().includes(normalizedQuery.toLowerCase());
      });

      if (!matchedName) {
        showMessage("Destination not found. Please choose a campus building.", "error");
        return;
      }

      dropdown.value = matchedName;
      input.value = matchedName;

      showRoute(matchedName);
    }

    // Display a route to the selected building
    async function showRoute(name) {
      const coords = campusLocations[name];

      if (!coords) {
        showMessage("Please select a valid destination.", "error");
        return;
      }
      showBuildingInfo(name);
      if (!campusMap) {
        initializeMap();
      }

      if (!campusMap) {
        showMessage("Map is not ready. Please refresh the page.", "error");
        return;
      }


      document.getElementById("destinationSearch").value = name;
      document.getElementById("destination").value = name;

      document.getElementById("message").textContent =
        "Route loading... Please wait.";

      document.getElementById("distanceResult").textContent =
        "Calculating distance...";

      document.getElementById("timeResult").textContent =
        "Calculating travel time...";

      if (routeLayer) {
        campusMap.removeLayer(routeLayer);
        routeLayer = null;
      }

      if (destinationMarker) {
        campusMap.removeLayer(destinationMarker);
        destinationMarker = null;
      }

      destinationMarker = L.circleMarker(coords, {
        radius: 13,
        color: "#ffffff",
        weight: 3,
        fillColor: "#ef4444",
        fillOpacity: 1
      })
        .addTo(campusMap)
        .bindPopup("<b>" + name + "</b>")
        .openPopup();
      campusMap.setView(coords, 18);

      try {

        const url =
          "https://router.project-osrm.org/route/v1/driving/" +
          selectedStart[1] + "," + selectedStart[0] + ";" +
          coords[1] + "," + coords[0] +
          "?overview=full&geometries=geojson&steps=true";

        const response = await fetch(url);

        if (!response.ok) {
          throw new Error("Route service unavailable");
        }

        const data = await response.json();

        if (!data.routes || data.routes.length === 0) {
          throw new Error("No route found");
        }

        const route = data.routes[0];

        routeLayer = L.geoJSON(route.geometry, {
          style: {
            color: "#7c3aed",
            weight: 6,
            opacity: 0.85
          }
        }).addTo(campusMap);

        campusMap.fitBounds(routeLayer.getBounds(), {
          padding: [35, 35]
        });

        const distanceKm = (route.distance / 1000).toFixed(2);
        const minutes = Math.ceil(route.duration / 60);

        document.getElementById("distanceResult").textContent =
          distanceKm + " km";

        document.getElementById("timeResult").textContent =
          minutes + " minutes (estimated)";
        // Display step-by-step route directions
        const routeStepsList = document.getElementById("routeSteps");
        const routeInstructions = document.getElementById("routeInstructions");

        routeStepsList.innerHTML = "";

        const steps = (route.legs || []).flatMap(leg => leg.steps || []);

        if (steps.length > 0) {
          routeInstructions.textContent =
            "Follow these directions to reach " + name + ".";

          steps.forEach(function (step, index) {
            const item = document.createElement("li");
            const maneuver = step.maneuver || {};
            const type = maneuver.type || "continue";
            const modifier = maneuver.modifier || "";
            const road = step.name ? " onto " + step.name : "";

            let instruction = "Continue";

            if (type === "depart") {
              instruction = "Start your journey";
            } else if (type === "arrive") {
              instruction = "You have arrived at " + name;
            } else if (type === "turn") {
              instruction = "Turn " + modifier;
            } else if (type === "roundabout") {
              instruction = "Enter the roundabout";
            } else if (type === "merge") {
              instruction = "Merge " + modifier;
            } else if (type === "fork") {
              instruction = "Keep " + modifier;
            } else if (modifier) {
              instruction = "Continue " + modifier;
            }

            item.textContent =
              (index + 1) + ". " + instruction + road;

            routeStepsList.appendChild(item);
          });
        } else {
          routeInstructions.textContent =
            "Detailed directions are not available for this route.";
        }
        showMessage("Route successfully displayed to " + name + ".", "success");

      } catch (error) {
        // Fallback: calculate straight-line distance
        const distance = calculateDistance(selectedStart, coords);
        const estimatedMinutes = Math.ceil((distance / 4) * 60);

        const straightLine = L.polyline(
          [selectedStart, coords],
          {
            color: "#7c3aed",
            weight: 5,
            dashArray: "8, 8"
          }
        ).addTo(campusMap);

        routeLayer = straightLine;

        campusMap.fitBounds(straightLine.getBounds(), {
          padding: [35, 35]
        });

        document.getElementById("distanceResult").textContent =
          distance.toFixed(2) + " km (approximate)";

        document.getElementById("timeResult").textContent =
          estimatedMinutes + " minutes (approximate)";

        showMessage(
          "Approximate route shown. The online route service is unavailable.",
          "success"
        );
      }

      recordDestination(name);
      saveRecentDestination(name);
    }

    // Calculate distance between two coordinates
    function calculateDistance(point1, point2) {
      const earthRadius = 6371;

      const lat1 = point1[0] * Math.PI / 180;
      const lat2 = point2[0] * Math.PI / 180;

      const deltaLat = (point2[0] - point1[0]) * Math.PI / 180;
      const deltaLon = (point2[1] - point1[1]) * Math.PI / 180;

      const a =
        Math.sin(deltaLat / 2) * Math.sin(deltaLat / 2) +
        Math.cos(lat1) * Math.cos(lat2) *
        Math.sin(deltaLon / 2) * Math.sin(deltaLon / 2);

      const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));

      return earthRadius * c;
    }
    // Display a message
    function showMessage(message, type) {
      const messageBox = document.getElementById("message");

      messageBox.textContent = message;
      messageBox.className = "status";

      if (type) {
        messageBox.classList.add(type);
      }
    }

    // Select a destination from dropdown
    document.getElementById("destination").addEventListener("change", function () {
      if (this.value) {
        showRoute(this.value);
      }
    });

    // Press Enter to search
    document.getElementById("destinationSearch").addEventListener("keydown", function (event) {
      if (event.key === "Enter") {
        searchDestination();
      }
    });

    // Clear search
    function clearSearch() {
      document.getElementById("destinationSearch").value = "";
      document.getElementById("destination").value = "";

      document.getElementById("distanceResult").textContent =
        "Distance will appear here.";

      document.getElementById("timeResult").textContent =
        "Travel time will appear here.";

      showMessage("Search cleared. Select a new destination.");
    }


    function resetMap() {
      if (routeLayer && campusMap) {
        campusMap.removeLayer(routeLayer);
        routeLayer = null;
      }

      if (destinationMarker && campusMap) {
        campusMap.removeLayer(destinationMarker);
        destinationMarker = null;
      }

      if (campusMap) {
        campusMap.setView(origin, 16);
      }

      clearSearch();
    }

    function clearRoute() {
      if (routeLayer && campusMap) {
        campusMap.removeLayer(routeLayer);
        routeLayer = null;
      }

      if (destinationMarker && campusMap) {
        campusMap.removeLayer(destinationMarker);
        destinationMarker = null;
      }

      const guidance = document.getElementById("routeGuidance");

      if (guidance) {
        guidance.innerHTML = "";
      }

      const routeSteps = document.getElementById("routeSteps");

      if (routeSteps) {
        routeSteps.innerHTML = "";
      }

      if (campusMap) {
        campusMap.setView(origin, 17);
      }
    }


  </script>
  <script>
    // ==========================================
    // RECENT DESTINATIONS
    // ==========================================

    function getRecentDestinations() {
      try {
        return JSON.parse(localStorage.getItem("recentDestinations")) || [];
      } catch (error) {
        return [];
      }
    }

    function saveRecentDestination(name) {
      let recent = getRecentDestinations();

      recent = recent.filter(function (item) {
        return item !== name;
      });

      recent.unshift(name);

      // Keep only the latest 5 destinations
      recent = recent.slice(0, 5);

      localStorage.setItem("recentDestinations", JSON.stringify(recent));

      displayRecentDestinations();
    }

    function displayRecentDestinations() {
      const list = document.getElementById("recentDestinations");
      const recent = getRecentDestinations();

      list.innerHTML = "";

      if (recent.length === 0) {
        list.innerHTML = "<li>No recent destinations yet.</li>";
        return;
      }

      recent.forEach(function (name) {
        const item = document.createElement("li");

        const nameText = document.createElement("span");
        nameText.textContent = name;

        const button = document.createElement("button");
        button.type = "button";
        button.className = "secondary";
        button.textContent = "Show Route";

        button.addEventListener("click", function () {
          showRoute(name);
        });

        item.appendChild(nameText);
        item.appendChild(button);

        list.appendChild(item);
      });
    }

    function clearRecentDestinations() {
      localStorage.removeItem("recentDestinations");
      displayRecentDestinations();
    }


    // ==========================================
    // CAMPUS ANALYTICS
    // ==========================================

    function getStoredObject(key) {
      try {
        return JSON.parse(localStorage.getItem(key)) || {};
      } catch (error) {
        return {};
      }
    }

    let destinationCounts = getStoredObject("iimtDestinationCounts");

    function recordDestination(name) {
      destinationCounts[name] = (destinationCounts[name] || 0) + 1;

      localStorage.setItem(
        "iimtDestinationCounts",
        JSON.stringify(destinationCounts)
      );

      updateAnalyticsDashboard();
    }

    // Animate dashboard numbers
    function animateCounter(element, target) {
      const start = Number(element.textContent) || 0;
      const duration = 600;
      const startTime = performance.now();

      function update(currentTime) {
        const progress = Math.min((currentTime - startTime) / duration, 1);
        const eased = 1 - Math.pow(1 - progress, 3);

        element.textContent = Math.round(
          start + (target - start) * eased
        );

        if (progress < 1) {
          requestAnimationFrame(update);
        }
      }

      requestAnimationFrame(update);
    }


    // Update analytics dashboard and chart
    function updateAnalyticsDashboard() {

      const entries = Object.entries(destinationCounts)
        .sort((a, b) => b[1] - a[1]);

      const total = entries.reduce((sum, item) => sum + item[1], 0);
      const unique = entries.length;

      animateCounter(
        document.getElementById("totalSearches"),
        total
      );

      animateCounter(
        document.getElementById("uniqueDestinations"),
        unique
      );
      const totalBuildingsElement = document.getElementById("totalBuildings");

      if (totalBuildingsElement) {
        animateCounter(
          totalBuildingsElement,
          Object.keys(campusLocations).length
        );
      }
      document.getElementById("topDestination").textContent =
        entries.length ? entries[0][0] : "—";

      // Update popular destinations list
      const results = document.getElementById("analyticsResults");
      results.innerHTML = "";

      // Update bar chart
      const chart = document.getElementById("analyticsChart");
      chart.innerHTML = "";

      if (entries.length === 0) {
        results.innerHTML = "<li>No analytics data available yet.</li>";

        chart.textContent =
          "Search destinations to generate your chart.";

        return;
      }

      const maxCount = Math.max(...entries.map(item => item[1]));

      entries.forEach(function (entry) {

        const name = entry[0];
        const count = entry[1];

        // Popular destinations list
        const item = document.createElement("li");

        const nameText = document.createElement("span");
        nameText.textContent = name;

        const countText = document.createElement("span");
        countText.className = "pill";
        countText.textContent = count + " searches";

        item.appendChild(nameText);
        item.appendChild(countText);
        results.appendChild(item);

        // Chart row
        const row = document.createElement("div");

        const heading = document.createElement("div");
        heading.style.display = "flex";
        heading.style.justifyContent = "space-between";
        heading.style.marginBottom = "5px";

        const label = document.createElement("strong");
        label.textContent = name;

        const value = document.createElement("span");
        value.textContent = count;

        heading.appendChild(label);
        heading.appendChild(value);

        // Chart background
        const track = document.createElement("div");
        track.style.height = "13px";
        track.style.background = "var(--primary-light)";
        track.style.borderRadius = "20px";
        track.style.overflow = "hidden";

        // Animated chart bar
        const bar = document.createElement("div");
        bar.style.height = "100%";
        bar.style.width = "0%";
        bar.style.background =
          "linear-gradient(90deg, #6d28d9, #a78bfa)";
        bar.style.borderRadius = "20px";
        bar.style.transition = "width 0.8s ease";

        track.appendChild(bar);

        row.appendChild(heading);
        row.appendChild(track);

        chart.appendChild(row);

        requestAnimationFrame(function () {
          bar.style.width = (count / maxCount * 100) + "%";
        });

      });
    }



    function resetAnalytics() {
      const confirmed = confirm("Are you sure you want to reset campus analytics?");

      if (!confirmed) return;

      destinationCounts = {};

      localStorage.removeItem("iimtDestinationCounts");

      updateAnalyticsDashboard();
    }

    // ==========================================
    // AI DESTINATION ASSISTANT
    // ==========================================
    const AI_API_URL = "http://127.0.0.1:5000";

    async function askAIAssistant() {
      const input = document.getElementById("aiQuery");
      const resultBox = document.getElementById("aiResult");

      const query = input.value.trim();

      if (!query) {
        resultBox.textContent = "Please enter what you are looking for.";
        return;
      }

      resultBox.textContent = "🤖 AI is thinking... Please wait.";

      try {
        const response = await fetch(AI_API_URL + "/recommend", {
          method: "POST",
          headers: {
            "Content-Type": "application/json"
          },
          body: JSON.stringify({
            query: query
          })
        });

        if (!response.ok) {
          throw new Error("AI server returned an error.");
        }

        const data = await response.json();

        // Support common response formats from the Flask API
        let suggestion =
          data.suggestion ||
          data.destination ||
          data.recommendation ||
          data.prediction ||
          data.result ||
          "";

        if (typeof suggestion !== "string") {
          suggestion = "";
        }

        if (!suggestion && typeof data.message === "string") {
          suggestion = data.message;
        }

        if (!suggestion) {
          resultBox.textContent =
            "AI response received, but no destination suggestion was found.";
          return;
        }

        resultBox.textContent = "✨ AI Suggestion: " + suggestion;

        // Check whether the AI suggestion matches a campus building
        const matchedName = Object.keys(campusLocations).find(function (name) {
          return name.toLowerCase() === suggestion.trim().toLowerCase();
        });

        if (matchedName) {
          document.getElementById("destinationSearch").value = matchedName;
          document.getElementById("destination").value = matchedName;

          const routeButton = document.createElement("button");
          routeButton.type = "button";
          routeButton.textContent = "Show Suggested Route";
          routeButton.style.marginTop = "10px";

          routeButton.addEventListener("click", function () {
            showRoute(matchedName);
          });

          resultBox.appendChild(document.createElement("br"));
          resultBox.appendChild(routeButton);
        }

      } catch (error) {
        resultBox.textContent =
          "AI service is not running. Please start your Flask backend and try again.";
      }
    }

    // Press Enter in AI input
    document.getElementById("aiQuery").addEventListener("keydown", function (event) {
      if (event.key === "Enter") {
        askAIAssistant();
      }
    });

    // AI Quick Suggestion Buttons
    function useAIPrompt(prompt) {
      const input = document.getElementById("aiQuery");

      input.value = prompt;

      askAIAssistant();
    }
    function clearAI() {
      document.getElementById("aiQuery").value = "";
      document.getElementById("aiResult").innerHTML =
        "Your AI assistant is ready. Ask me where you want to go!";
    }


    function filterFacilities() {
      const searchInput = document.getElementById("facilitySearch");

      if (!searchInput) return;

      const searchText = searchInput.value.toLowerCase().trim();

      const cards = document.querySelectorAll(
        "#facilities .feature-card"
      );

      cards.forEach(function (card) {
        const cardText = card.textContent.toLowerCase();

        card.style.display = cardText.includes(searchText)
          ? ""
          : "none";
      });
    }

    function clearFacilitySearch() {
      const searchInput = document.getElementById("facilitySearch");

      if (!searchInput) return;

      searchInput.value = "";
      filterFacilities();
    }


    // ==========================================
    // VOICE SEARCH
    // ==========================================

    function startVoiceSearch() {
      const SpeechRecognition =
        window.SpeechRecognition || window.webkitSpeechRecognition;

      if (!SpeechRecognition) {
        showMessage(
          "Voice search is not supported in this browser. Please use Google Chrome.",
          "error"
        );
        return;
      }

      const recognition = new SpeechRecognition();

      recognition.lang = "en-IN";
      recognition.interimResults = false;
      recognition.maxAlternatives = 1;

      showMessage("🎙️ Listening... Please speak a building name.");

      recognition.onresult = function (event) {
        const spokenText = event.results[0][0].transcript;

        document.getElementById("destinationSearch").value = spokenText;

        searchDestination();
      };

      recognition.onerror = function () {
        showMessage(
          "Voice search could not recognize your speech. Please try again.",
          "error"
        );
      };

      recognition.onend = function () {
        console.log("Voice search ended.");
      };

      recognition.start();
    }
  </script>
  <script>
    // ==========================================
    // DARK MODE
    // ==========================================

    function toggleDarkMode() {
      document.body.classList.toggle("dark-mode");

      const isDark = document.body.classList.contains("dark-mode");

      localStorage.setItem("iimtDarkMode", isDark ? "enabled" : "disabled");

      const button = document.getElementById("darkModeButton");

      button.textContent = isDark ? "☀️ Light Mode" : "🌙 Dark Mode";

      // Refresh map display after changing theme
      if (campusMap) {
      }
    }

    // Load saved theme
    function loadDarkMode() {
      const savedMode = localStorage.getItem("iimtDarkMode");

      if (savedMode === "enabled") {
        document.body.classList.add("dark-mode");
        document.getElementById("darkModeButton").textContent = "☀️ Light Mode";
      }
    }


    // ==========================================
    // STUDENT FEEDBACK
    // ==========================================

    document.getElementById("feedbackForm").addEventListener("submit", function (event) {
      event.preventDefault();

      const name = document.getElementById("studentName").value.trim();
      const feedback = document.getElementById("studentFeedback").value.trim();

      const message = document.getElementById("feedbackMessage");


      if (!name || !feedback) {
        message.textContent = "Please fill in all feedback details.";
        message.className = "status error";
        return;
      }

      let feedbackList = [];

      try {
        feedbackList = JSON.parse(
          localStorage.getItem("iimtFeedback") || "[]"
        );
      } catch (error) {
        feedbackList = [];
      }

      feedbackList.push({
        name: name,
        feedback: feedback,
        date: new Date().toLocaleString()
      });

      localStorage.setItem(
        "iimtFeedback",
        JSON.stringify(feedbackList)
      );

      message.textContent = "Thank you! Your feedback has been saved successfully.";
      message.className = "status success";

      document.getElementById("feedbackForm").reset();
    });

    // ==========================================
    // INITIALIZE PROJECT
    // ==========================================

    function initializeProject() {
      populateDestinations();
      loadDarkMode();
      updateAnalyticsDashboard();
      displayRecentDestinations();
      initializeMap();
    }

    // Start after the complete page has loaded
    window.addEventListener("load", initializeProject);
    function updateCampusClock() {
      const now = new Date();

      document.getElementById("liveClock").textContent =
        now.toLocaleTimeString("en-IN");

      document.getElementById("liveDate").textContent =
        now.toLocaleDateString("en-IN", {
          weekday: "long",
          day: "numeric",
          month: "long",
          year: "numeric"
        });
    }

    updateCampusClock();
   setInterval(updateCampusClock, 1000);
  </script>
<script>
if ("serviceWorker" in navigator) {
  window.addEventListener("load", function () {
    navigator.serviceWorker.register("./sw.js")
      .then(function () {
        console.log("Smart Campus PWA is ready.");
      })
      .catch(function (error) {
        console.error("PWA registration failed:", error);
      });
  });
}
</script>
<script>
if ("serviceWorker" in navigator) {
  window.addEventListener("load", () => {
    navigator.serviceWorker.register("./service-worker.js")
      .then(() => console.log("PWA Service Worker Registered"))
      .catch(error => console.error("PWA Error:", error));
  });
}
</script>
</body>

</html>
