<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>C4GT Wiki</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      margin: 20px;
    }
    .dropdown {
      margin-bottom: 15px;
    }
    .header {
      font-size: 18px;
      font-weight: bold;
      cursor: pointer;
      color: #0073e6;
      margin-bottom: 5px;
    }
    .content {
      display: none;
      padding-left: 15px;
      margin-bottom: 10px;
    }
    .content a {
      display: block;
      color: #333;
      text-decoration: none;
      margin: 5px 0;
    }
    .content a:hover {
      color: #0073e6;
    }
  </style>
</head>
<body>

<div class="dropdown">
  <div class="header" onclick="toggleDropdown(this)">Dedicated Mentoring Program</div>
  <div class="content">
    <a href="https://github.com/Code4GovTech/C4GT/wiki/Dedicated-Mentoring-Program-%E2%80%90-2024-Project-List">Coding Projects List (2024)</a>
    <a href="https://github.com/Code4GovTech/C4GT/wiki/Dedicated-Mentoring-Program-2024-%E2%80%90-Design-Projects-List">Design Projects List (2024)</a>
    <a href="https://www.codeforgovtech.in/c4gt-2024">About C4GT's DMP 2024</a>
    <a href="https://milestones.c4gt.samagra.io/docs/2024/">Milestones (2024)</a>
    <a href="https://github.com/Code4GovTech/C4GT/wiki/2024-DMP-Projects">Projects List (2023)</a>
  </div>
</div>

<div class="dropdown">
  <div class="header" onclick="toggleDropdown(this)">C4GT Community Campaigns</div>
  <div class="content">
    <a href="https://github.com/Code4GovTech/C4GT/wiki/C4GT-Community-Campaign-1">Community Campaign 1</a>
  </div>
</div>

<div class="dropdown">
  <div class="header" onclick="toggleDropdown(this)">Open Community Projects</div>
  <div class="content">
    <a href="https://github.com/Code4GovTech/C4GT/wiki/How-to-participate-as-an-organisation">How to participate as an organization</a>
    <a href="https://github.com/Code4GovTech/C4GT/wiki/Types-of-projects-&-examples">Types of projects & examples</a>
    <a href="https://github.com/Code4GovTech/C4GT/wiki/Guidelines-Ticket-Creation">Guidelines for project listing</a>
  </div>
</div>

<div class="dropdown">
  <div class="header" onclick="toggleDropdown(this)">Augtoberfest</div>
  <div class="content">
    <a href="https://github.com/Code4GovTech/C4GT/wiki/Augtoberfest:-A-Month%E2%80%90Long-Open-Source-Challenge">Augtoberfest Contributor Guide</a>
  </div>
</div>

<div class="dropdown">
  <div class="header" onclick="toggleDropdown(this)">Standards and Frameworks</div>
  <div class="content">
    <a href="https://github.com/Code4GovTech/C4GT/wiki/DPG-Contribution-Readiness-Framework">DPG Contribution Readiness Framework</a>
  </div>
</div>

<script>
  function toggleDropdown(header) {
    const content = header.nextElementSibling;
    if (content.style.display === "block") {
      content.style.display = "none";
    } else {
      content.style.display = "block";
    }
  }
</script>

</body>
</html>

