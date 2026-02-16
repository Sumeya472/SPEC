<template>
  <section class="about">
    <div class="container">
      <h2>About Me</h2>
      <p>
        I am Sumeya Seid, a passionate UI/UX Designer and Frontend Developer. I
        create modern, responsive, and user-friendly web experiences.
      </p>
      <ul class="skills">
        <li>HTML, CSS, JavaScript</li>
        <li>React</li>
        <li>UI/UX Design</li>
        <li>Responsive Web Design</li>
      </ul>
    </div>
  </section>
</template>

<script>
export default {
  name: "About",
};
</script>

<style scoped>
.about {
  padding: 5rem 2rem;
  background: #111827;
  color: #fff;
  text-align: center;
}

.about h2 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  color: #00ffff;
}

.about p {
  max-width: 700px;
  margin: 0 auto 2rem;
  line-height: 1.7;
  font-size: 1.2rem;
}

.skills {
  list-style: none;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
}

.skills li {
  background: #00ffff;
  color: #000;
  padding: 0.5rem 1rem;
  border-radius: 5px;
  font-weight: bold;
}
</style>
