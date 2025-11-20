<template>
  <div>
    <div class="input-wrapper">
      <input
        type="text"
        class="input-text"
        @click="change()"
        placeholder="Tìm kiếm..."
      />
      <div class="popup-suggestions">
        <div class="suggestion-item">Gợi ý 1</div>
        <div class="suggestion-item">Gợi ý 2</div>
        <div class="suggestion-item">Gợi ý 3</div>
      </div>
    </div>
    <div class="popup-container">
      <div class="popup-card">
        <div class="popup-header">
          <span class="popup-title">Thông báo</span>
          <button class="popup-close">&times;</button>
        </div>
        <div class="popup-body">Nội dung thông báo ở đây.</div>
        <div class="popup-footer">
          <button class="popup-action">OK</button>
        </div>
      </div>
    </div>
    <b-button size="sm" @click="toggle">
      {{ show ? "Hide" : "Show" }} Alert
    </b-button>
    <b-alert v-model="show" class="mt-3" dismissible @dismissed="dismissed">
      Hello {{ name }}!
    </b-alert>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: "BootstrapVue",
      show: true,
    };
  },
  watch: {
    show(newVal) {
      console.log("Alert is now " + (newVal ? "visible" : "hidden"));
    },
  },
  methods: {
    change() {},
    toggle() {
      console.log("Toggle button clicked");
      this.show = !this.show;
    },
    dismissed() {
      console.log("Alert dismissed");
    },
  },
};
</script>

<style>
body {
  padding: 1rem;
}
.popup-container {
  position: fixed;
  bottom: 20px;
  right: 20px;
  z-index: 9999;
}
.popup-card {
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  width: 300px;
  max-width: 90%;
  overflow: hidden;
}
.popup-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid #eee;
  background-color: #f9f9f9;
}
.popup-title {
  font-weight: 600;
  font-size: 16px;
}
.popup-close {
  border: none;
  background: none;
  font-size: 18px;
  cursor: pointer;
}
.popup-body {
  padding: 12px 16px;
  font-size: 14px;
  color: #333;
}
.popup-footer {
  padding: 12px 16px;
  border-top: 1px solid #eee;
  text-align: right;
}
.popup-action {
  background-color: #1a73e8;
  color: #fff;
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}
.popup-action:hover {
  background-color: #1669c1;
}
@keyframes slideIn {
  from {
    transform: translateY(20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.popup-card {
  animation: slideIn 0.3s ease-out;
}
.input-wrapper {
  position: relative; /* popup tuyệt đối sẽ căn vào đây */
  width: 300px;
  margin: 50px auto;
  font-family: Arial, sans-serif;
}

.input-text {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  outline: none;
}
.input-text:focus {
  border-color: #1a73e8;
}
.popup-suggestions {
  display: none; /* ẩn mặc định */
  position: absolute;
  top: 100%; /* xuất hiện ngay dưới input */
  left: 0;
  width: 100%;
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  margin-top: 4px;
  animation: slideDown 0.2s ease-out;
  z-index: 100;
}
.suggestion-item {
  padding: 8px 12px;
  cursor: pointer;
}
.suggestion-item:hover {
  background-color: #f1f3f4;
}
.input-wrapper:focus-within .popup-suggestions {
  display: block;
}
</style>
