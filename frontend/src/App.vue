<template>
  <div id="app">
    <h1>QR Code Generator</h1>
    <input v-model="url" placeholder="Enter URL">
    <button @click="generateQRCode">Generate QR Code</button>
    <div v-if="qrCodeUrl">
      <img :src="qrCodeUrl" alt="QR Code">
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      url: '',
      qrCodeUrl: ''
    };
  },
  methods: {
    async generateQRCode() {
      if (!this.url) {
        alert('Please enter a URL');
        return;
      }
      try {
        const response = await fetch(`http://localhost:8000/api/generate?url=${encodeURIComponent(this.url)}`);
        if (response.ok) {
          const blob = await response.blob();
          this.qrCodeUrl = URL.createObjectURL(blob);
        } else {
          alert('Failed to generate QR code');
        }
      } catch (error) {
        console.error('Error generating QR code:', error);
        alert('An error occurred while generating the QR code');
      }
    }
  }
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
