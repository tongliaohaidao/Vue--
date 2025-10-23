<template>
    <li class="base-brand-item">
        <a href="#">
          <img src="@/assets/images/hot1.png" alt="" />
        </a>
    </li>
</template>

<script>
export default {

}
</script>

<style>
.base-brand-item {
  margin-top: 60px;
  padding-bottom: 40px;
  overflow: hidden;
  background-color: #F5F5F5;
}
.base-brand-item .title {
  position: relative;
  margin-bottom: 40px;
}
.base-brand-item .button {
  display: flex;
  position: absolute;
  right: 0;
  top: 47px;
}
.base-brand-item .button a {
  display: block;
  width: 20px;
  height: 20px;
  background-color: #ddd;
  text-align: center;
  line-height: 20px;
  color: #fff;
}
.base-brand-item .button a:nth-child(2) {
  margin-left: 12px;
  background-color: #00BE9A;
}
.base-brand-item .bd ul {
  display: flex;
  justify-content: space-between;
}
.base-brand-item .bd li {
  width: 244px;
  height: 306px;
}
</style>