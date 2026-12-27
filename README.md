
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="My personal portfolio website">
  <title>My Portfolio | Personal Website</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, sans-serif;
      background: #10101c;
      color: #f5f5fa;
      line-height: 1.7;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      width: 88%;
      max-width: 1100px;
      margin: auto;
    }

    /* Navigation */
    header {
      padding: 1.2rem 0;
      border-bottom: 1px solid #29293c;
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .logo {
      font-size: 1.5rem;
      font-weight: bold;
      color: #a78bfa;
    }

    .nav-links {
      display: flex;
      gap: 1.5rem;
      list-style: none;
    }

    .nav-links a:hover {
      color: #a78bfa;
    }

    /* Hero */
    .hero {
      min-height: 75vh;
      display: flex;
      align-items: center;
      padding: 4rem 0;
    }

    .hero-content {
      max-width: 750px;
    }

    .hero h1 {
      font-size: clamp(2.5rem, 7vw, 4.5rem);
      line-height: 1.15;
      margin: 1rem 0;
    }

    .highlight {
      color: #a78bfa;
    }

    .hero p {
      color: #b5b5c8;
      max-width: 600px;
      margin-bottom: 2rem;
    }

    .btn {
      display: inline-block;
      background: #8b5cf6;
      padding: 0.8rem 1.5rem;
      border-radius: 8px;
      font-weight: bold;
      transition: 0.3s;
    }

    .btn:hover {
      background: #7c3aed;
      transform: translateY(-3px);
    }

    /* General sections */
    section {
      padding: 4rem 0;
    }

    .section-title {
      font-size: 2rem;
      margin-bottom: 2rem;
    }

    .section-title span {
      color: #a78bfa;
    }

    .about-text {
      color: #b5b5c8;
      max-width: 750px;
    }

    /* Skills - Flexbox */
    .skills-list {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .skill {
      background: #202035;
      border: 1px solid #373750;
      padding: 0.8rem 1.4rem;
      border-radius: 8px;
      color: #c4b5fd;
    }

    /* Projects - CSS Grid */
    .project-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 1.5rem;
    }

    .project-card {
      background: #202035;
      padding: 1.8rem;
      border-radius: 12px;
      border: 1px solid #373750;
      transition: 0.3s;
    }

    .project-card:hover {
      transform: translateY(-5px);
      border-color: #a78bfa;
    }

    .project-card h3 {
      color: #c4b5fd;
      margin-bottom: 0.7rem;
    }

    .project-card p {
      color: #b5b5c8;
      margin-bottom: 1rem;
    }

    .project-link {
      color: #a78bfa;
      font-weight: bold;
    }

    /* Contact */
    .contact-text {
      color: #b5b5c8;
      margin-bottom: 1.5rem;
    }

    .contact-links {
      display: flex;
      flex-wrap: wrap;
      gap: 1.5rem;
    }

    .contact-links a {
      color: #c4b5fd;
    }

    .contact-links a:hover {
      text-decoration: underline;
    }

    /* Footer */
    footer {
      text-align: center;
      padding: 1.5rem;
      border-top: 1px solid #29293c;
      color: #88889e;
    }

    /* Mobile responsive */
    @media (max-width: 650px) {
      .nav-links {
        width: 100%;
        justify-content: space-between;
        gap: 0.6rem;
        font-size: 0.85rem;
      }

      .hero {
        min-height: 65vh;
      }

      .project-grid {
        grid-template-columns: 1fr;
      }

      .section-title {
        font-size: 1.7rem;
      }
    }
  </style>
</head>

<body>

  <header>
    <nav class="container" aria-label="Main navigation">
      <a href="#home" class="logo">MyPortfolio.</a>

      <ul class="nav-links">
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>

    <!-- Introduction -->
    <section class="hero container" id="home">
      <div class="hero-content">
        <p class="highlight">HELLO, WELCOME TO MY PORTFOLIO</p>

        <h1>
          Hi, I'm <span class="highlight">Your Name</span>.<br>
          Aspiring Web Developer.
        </h1>

        <p>
          I'm passionate about creating beautiful, responsive
          and user-friendly websites. I enjoy learning new
          technologies and turning creative ideas into reality.
        </p>

        <a href="#projects" class="btn">Explore My Work</a>
      </div>
    </section>

    <!-- About -->
    <section id="about">
      <div class="container">
        <h2 class="section-title">About <span>Me</span></h2>

        <p class="about-text">
          I'm a motivated learner interested in web development
          and modern technology. I enjoy building websites,
          solving problems and improving my coding skills.
          My goal is to become a skilled developer and create
          meaningful digital experiences.
        </p>
      </div>
    </section>

    <!-- Skills -->
    <section id="skills">
      <div class="container">
        <h2 class="section-title">My <span>Skills</span></h2>

        <div class="skills-list">
          <span class="skill">HTML5</span>
          <span class="skill">CSS3</span>
          <span class="skill">JavaScript</span>
          <span class="skill">Responsive Design</span>
          <span class="skill">Flexbox</span>
          <span class="skill">CSS Grid</span>
          <span class="skill">Git & GitHub</span>
        </div>
      </div>
    </section>

    <!-- Projects -->
    <section id="projects">
      <div class="container">
        <h2 class="section-title">Featured <span>Projects</span></h2>

        <div class="project-grid">

          <article class="project-card">
            <h3>Personal Portfolio</h3>
            <p>
              A responsive personal website built using
              HTML and CSS to showcase my skills and work.
            </p>
            <a href="#" class="project-link">View Project →</a>
          </article>

          <article class="project-card">
            <h3>Landing Page</h3>
            <p>
              A modern landing page featuring a clean layout,
              attractive colors and responsive design.
            </p>
            <a href="#" class="project-link">View Project →</a>
          </article>

          <article class="project-card">
            <h3>To-Do List</h3>
            <p>
              A simple task management application
              designed to organize everyday activities.
            </p>
            <a href="#" class="project-link">View Project →</a>
          </article>

          <article class="project-card">
            <h3>Coming Soon</h3>
            <p>
              I'm currently learning and developing
              exciting new projects. Stay connected!
            </p>
            <a href="#contact" class="project-link">Get in Touch →</a>
          </article>

        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact">
      <div class="container">
        <h2 class="section-title">Get in <span>Touch</span></h2>

        <p class="contact-text">
          Have an opportunity or want to connect?
          Feel free to reach out!
        </p>

        <div class="contact-links">
          <a href="mailto:yourmail@example.com">Email</a>
          <a href="https://github.com/yourusername"
             target="_blank" rel="noopener noreferrer">GitHub</a>
          <a href="https://www.linkedin.com/in/yourusername"
             target="_blank" rel="noopener noreferrer">LinkedIn</a>
        </div>
      </div>
    </section>

  </main>

  <footer>
    <p>© 2026 Your Name. Built with HTML & CSS.</p>
  </footer>

</body>
</html>
