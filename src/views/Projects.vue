<template>
  <section class="projects" id="projects">
    <div class="container">
      <h2>My Projects</h2>
      <div class="project-list">
        <div class="project-card" v-for="project in projects" :key="project.id">
          <h3>{{ project.title }}</h3>
          <p>{{ project.description }}</p>
          <a :href="project.link" target="_blank" class="btn">View Project</a>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "Projects",
  data() {
    return {
      projects: [
        {
          id: 1,
          title: "Portfolio Website",
          description: "A responsive portfolio to showcase my work.",
          link: "https://github.com/Sumeya472/my-portfolio",
        },
        {
          id: 2,
          title: "nested todo list",
          description:
            "A modern todo list that we can list things that we want to do.",
          link: "https://github.com/Sumeya472/Todo-list",
        },
        {
          id: 3,
          title: "a modern online shoping app design",
          description: "A modern page design for a startup.",
          link: "https://www.figma.com/design/TzbmjNMjhigAFioK3Gkx1k/Untitled?node-id=0-1&t=cI4cWmbhrvaMZh9y-1",
        },
        {
          id: 4,
          title: "countdown app",
          description:
            "A countdown app that counts events that we added and do many things.",
          link: "https://github.com/Sumeya472/countdown-app",
        },
        {
          id: 5,
          title: "a website ",
          description: "Design for good faith .",
          link: "https://github.com/Sumeya472/Ihsan",
        },
      ],
    };
  },
};
</script>

<style scoped>
.projects {
  padding: 5rem 2rem;
  background: #0d1117;
  color: #fff;
  text-align: center;
}

.projects h2 {
  font-size: 2.5rem;
  margin-bottom: 2rem;
  color: #00ffff;
}

.project-list {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem;
  justify-content: center;
}

.project-card {
  background: #1f2937;
  padding: 1.5rem;
  border-radius: 10px;
  width: 300px;
  transition: transform 0.3s;
}

.project-card:hover {
  transform: translateY(-10px);
}

.project-card h3 {
  margin: 0.5rem 0;
  color: #00ffff;
}

.project-card p {
  font-size: 1rem;
  margin-bottom: 1rem;
}

.project-card .btn {
  background: #00ffff;
  color: #000;
  padding: 0.5rem 1rem;
  border-radius: 5px;
  text-decoration: none;
  font-weight: bold;
}

.project-card .btn:hover {
  background: #00cccc;
}
</style>
