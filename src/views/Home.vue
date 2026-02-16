<template>
  <section class="hero">
    <div class="container hero-content">
      <h1>Hello, I'm Sumeya Seid</h1>
      <p class="typing-text">{{ typedText }}</p>
      <a href="#projects" class="btn">View My Work</a>
    </div>
  </section>
</template>

<script>
export default {
  name: "Home",
  data() {
    return {
      texts: ["UI/UX Designer", "Frontend Developer", "Creative Thinker"],
      typedText: "",
      typingIndex: 0,
      charIndex: 0,
    };
  },
  mounted() {
    this.startTyping();
  },
  methods: {
    startTyping() {
      const currentText = this.texts[this.typingIndex];
      if (this.charIndex < currentText.length) {
        this.typedText += currentText.charAt(this.charIndex);
        this.charIndex++;
        setTimeout(this.startTyping, 150);
      } else {
        setTimeout(this.eraseText, 2000);
      }
    },
    eraseText() {
      if (this.charIndex > 0) {
        this.typedText = this.typedText.slice(0, -1);
        this.charIndex--;
        setTimeout(this.eraseText, 100);
      } else {
        this.typingIndex = (this.typingIndex + 1) % this.texts.length;
        setTimeout(this.startTyping, 500);
      }
    },
  },
};
</script>

<style scoped>
.hero {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  background: #0d1117;
  color: #fff;
  text-align: center;
  padding: 2rem;
}

.hero h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.typing-text {
  font-size: 1.5rem;
  color: #00ffff;
  min-height: 2rem;
}

.btn {
  display: inline-block;
  margin-top: 1.5rem;
  padding: 0.8rem 1.5rem;
  background: #00ffff;
  color: #000;
  font-weight: bold;
  border-radius: 5px;
  text-decoration: none;
  transition: 0.3s;
}

.btn:hover {
  background: #00cccc;
}
</style>
