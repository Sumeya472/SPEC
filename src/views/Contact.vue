<template>
  <section class="contact">
    <div class="container">
      <h2>Contact Me</h2>
      <p>Get in touch!</p>
      <form @submit.prevent="submitForm">
        <input type="text" v-model="name" placeholder="Your Name" required />
        <input type="email" v-model="email" placeholder="Your Email" required />
        <textarea
          v-model="message"
          placeholder="Your Message"
          required
        ></textarea>
        <button type="submit" class="btn">Send Message</button>
      </form>
      <p v-if="submitted" class="success-msg">
        Thank you! Your message has been sent.
      </p>
    </div>
  </section>
</template>

<script>
export default {
  name: "Contact",
  data() {
    return {
      name: "",
      email: "",
      message: "",
      submitted: false,
    };
  },
  methods: {
    submitForm() {
      this.submitted = true;
      this.name = "";
      this.email = "";
      this.message = "";
      setTimeout(() => (this.submitted = false), 4000);
    },
  },
};
</script>

<style scoped>
.contact {
  padding: 5rem 2rem;
  background: #111827;
  color: #fff;
  text-align: center;
}

.contact h2 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  color: #00ffff;
}

.contact form {
  max-width: 500px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.contact input,
.contact textarea {
  padding: 0.8rem 1rem;
  border-radius: 5px;
  border: none;
  font-size: 1rem;
}

.contact textarea {
  resize: vertical;
  min-height: 120px;
}

.contact .btn {
  background: #00ffff;
  color: #000;
  padding: 0.8rem;
  border-radius: 5px;
  font-weight: bold;
  cursor: pointer;
  border: none;
}

.contact .btn:hover {
  background: #00cccc;
}

.success-msg {
  margin-top: 1rem;
  color: #4ade80;
  font-weight: bold;
}
</style>
