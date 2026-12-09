<script setup>
import { ref } from "vue";

const product = ref([
  {
    category: "甜甜圈",
    content: "尺寸：14x14cm",
    description:
      "濃郁的草莓風味，中心填入滑順不膩口的卡士達內餡，帶來滿滿幸福感！",
    id: "-L9tH8jxVb2Ka_DYPwng",
    is_enabled: 1,
    origin_price: 150,
    price: 99,
    title: "草莓莓果夾心圈",
    unit: "個",
    num: 10,
    imageUrl:
      "https://images.unsplash.com/photo-1583182332473-b31ba08929c8?ixid=MnwxMjA3fDB8MHxzZWFyY2h8NzR8fGRvbnV0fGVufDB8fDB8fA%3D%3D&ixlib=rb-1.2.1&auto=format&fit=crop&w=700&q=60",
    imagesUrl: [
      "https://images.unsplash.com/photo-1626094309830-abbb0c99da4a?ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=2832&q=80",
      "https://images.unsplash.com/photo-1559656914-a30970c1affd?ixid=MnwxMjA3fDB8MHxzZWFyY2h8MTY0fHxkb251dHxlbnwwfHwwfHw%3D&ixlib=rb-1.2.1&auto=format&fit=crop&w=700&q=60",
    ],
  },
  {
    category: "蛋糕",
    content: "尺寸：6寸",
    description:
      "蜜蜂蜜蛋糕，夾層夾上酸酸甜甜的檸檬餡，清爽可口的滋味讓人口水直流！",
    id: "-McJ-VvcwfN1_Ye_NtVA",
    is_enabled: 0,
    origin_price: 1000,
    price: 900,
    title: "蜂蜜檸檬蛋糕",
    unit: "個",
    num: 1,
    imageUrl:
      "https://images.unsplash.com/photo-1627834377411-8da5f4f09de8?ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=1001&q=80",
    imagesUrl: [
      "https://images.unsplash.com/photo-1618888007540-2bdead974bbb?ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=987&q=80",
    ],
  },
  {
    category: "蛋糕",
    content: "尺寸：6寸",
    description: "法式煎薄餅加上濃郁可可醬，呈現經典的美味及口感。",
    id: "-McJ-VyqaFlLzUMmpPpm",
    is_enabled: 1,
    origin_price: 700,
    price: 600,
    title: "暗黑千層",
    unit: "個",
    num: 15,
    imageUrl:
      "https://images.unsplash.com/photo-1505253149613-112d21d9f6a9?ixid=MnwxMjA3fDB8MHxzZWFyY2h8NDZ8fGNha2V8ZW58MHx8MHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=700&q=60",
    imagesUrl: [
      "https://images.unsplash.com/flagged/photo-1557234985-425e10c9d7f1?ixid=MnwxMjA3fDB8MHxzZWFyY2h8MTA5fHxjYWtlfGVufDB8fDB8fA%3D%3D&ixlib=rb-1.2.1&auto=format&fit=crop&w=700&q=60",
      "https://images.unsplash.com/photo-1540337706094-da10342c93d8?ixid=MnwxMjA3fDB8MHxzZWFyY2h8NDR8fGNha2V8ZW58MHx8MHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=700&q=60",
    ],
  },
]);

const filterProduct = ref({});

const productShow = (id) => {
  filterProduct.value = {
    ...product.value.filter((item) => item.id === id)[0],
  };
};
</script>

<template>
  <h1 style="color: blue">產品列表</h1>
  <table>
    <thead>
      <tr>
        <th>產品名稱</th>
        <th>原價</th>
        <th>售價</th>
        <th>是否啟用</th>
        <th>產品詳細資訊</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="item in product" :key="item.id">
        <td>{{ item.title }}</td>
        <td>{{ item.origin_price }}</td>
        <td>{{ item.price }}</td>
        <td :style="{ color: item.is_enabled ? 'green' : 'red' }">
          {{ item.is_enabled ? "啟用" : "未啟用" }}
        </td>
        <td>
          <button type="button" @click="productShow(item.id)">詳細資訊</button>
        </td>
      </tr>
    </tbody>
  </table>

  <div
    v-if="filterProduct.id"
    class="productInfo"
    style="display: flex; flex-direction: column"
  >
    <div class="baseInfo" style="display: flex">
      <div>品名：{{ filterProduct.title }}</div>
      <div>{{ filterProduct.content }}</div>
    </div>
    <div class="description" style="display: flex">
      {{ filterProduct.description }}
    </div>
    <div class="price" style="display: flex">
      <div>原價：{{ filterProduct.origin_price }}</div>
      <div>售價：{{ filterProduct.price }}</div>
      <div>數量：{{ filterProduct.num }}</div>
    </div>
    <div class="img" style="display: flex">
      <div class="main">
        <img :src="filterProduct.imageUrl" alt="product_mainPic" />
      </div>
      <div class="second" style="display: flex; flex-direction: column">
        <div class="pic">
          <img :src="filterProduct.imagesUrl[0]" alt="product_secPic1" />
        </div>
        <div
          class="pic"
          :style="{
            visibility: filterProduct.imagesUrl[1] ? 'visible' : 'hidden',
          }"
        >
          <img :src="filterProduct.imagesUrl[1]" alt="product_secPic2" />
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
table {
  border: 2px solid black;
  border-collapse: collapse;
  margin: 50px 0;
}
table thead tr th,
div {
  border: 2px solid black;
  font-size: 20px;
  text-align: center;
}
table tbody tr td {
  padding: 10px;
  border: 2px solid black;
  font-size: 20px;
  font-weight: 500;
}
button {
  border-radius: 10px;
  padding: 10px 20px;
  font-size: 20px;
  font-weight: bold;
  background-color: lightgray;
}

.productInfo {
  margin-bottom: 50px;
}

.baseInfo > div,
.price > div {
  flex: 1;
  min-width: 0;
}
.description {
  justify-content: center;
}
.img {
  display: flex;
  height: 400px;
  gap: 12px;
}

.main {
  flex: 2;
  min-width: 0;
}

.second {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.second .pic {
  flex: 1;
  min-height: 0;
}

.img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
</style>
