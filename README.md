# sample-website-
A simple, responsive portfolio website built with HTML, CSS and JavaScript, featuring a dark/light theme toggle. Ready to deploy on GitHub Pages.

// Footer year
document.getElementById("year").textContent = new Date().getFullYear();

// Mobile menu
const menu = document.getElementById("menu");
document.getElementById("menu-btn").addEventListener("click", () => {
  menu.classList.toggle("open");
});
menu.querySelectorAll("a").forEach((link) =>
  link.addEventListener("click", () => menu.classList.remove("open"))
);

// Dark / light theme (remembers choice)
const themeBtn = document.getElementById("theme-btn");
const root = document.documentElement;

function applyTheme(theme) {
  root.setAttribute("data-theme", theme);
  themeBtn.textContent = theme === "dark" ? "☀️" : "🌙";
  try { localStorage.setItem("theme", theme); } catch (e) {}
}

let saved = null;
try { saved = localStorage.getItem("theme"); } catch (e) {}
applyTheme(
  saved || (window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light")
);

themeBtn.addEventListener("click", () => {
  applyTheme(root.getAttribute("data-theme") === "dark" ? "light" : "dark");
});

// Contact form (demo only: no backend)
document.getElementById("contact-form").addEventListener("submit", (e) => {
  e.preventDefault();
  const name = document.getElementById("name").value.trim();
  document.getElementById("form-status").textContent =
    `Thanks, ${name}! (Demo form: connect a service like Formspree to receive messages.)`;
  e.target.reset();
});
