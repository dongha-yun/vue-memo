<script setup>
import {reactive} from "vue";
import {StorageService} from "@/services/StorageService";

// 스토리지 서비스 생성
const storageService = new StorageService("myMemo");

// 반응형 상태
const state = reactive({
  memos: []
});

// 메모 데이터 삭제
const remove = (id) => {
  if (!window.confirm('삭제하시겠습니까?')) {
    return;
  }

  // 데이터 삭제
  storageService.delItem(id);

  // 데이터 로드
  state.memos = storageService.getItems();
}

// 커스텀 생성 훅
(async function onCreated() {
  state.memos = storageService.getItems();
})();
</script>

<template>
  <div class="memo-list">
    <!-- 메모를 순회하며 출력 -->
    <router-link :to="`/memos/${m.id}`" class="item" v-for="m in state.memos">
      <div class="d-flex pt-3">
        <div class="pb-3 mb-0 w-100">
          <div class="d-flex justify-content-between">
            <!-- 메모 제목 -->
            <b>{{ m.title }}</b>
            <div>
              <span class="delete-btn" role="button" @click.prevent="remove(m.id)">삭제</span> <!-- ① -->
            </div>
          </div>
          <!-- 메모 내용 -->
          <div class="mt-2">{{ m.content }}</div>
        </div>
      </div>
    </router-link>
    <router-link to="/memos/add" class="add btn btn-light">+ 추가하기</router-link>
  </div>
</template>

<style lang="scss" scoped>
.memo-list {
  .item {
    position: relative; // 🔥 카드 내부 기준
    background: #f8f9fa;
    border: 1px solid #eee;
    display: block;
    color: #000;
    text-decoration: none;
    padding: 20px 30px;
    margin: 15px 0;

    &:hover {
      border-color: #aaa;
    }

    // .delete-btn {
    // position: absolute;
    // top: 15px;
    // right: 12px;
    // font-size: 13px;
    // color: #dc3545;
    // cursor: pointer;
    // }
  }

  .add {
    display: block;
    padding: 25px;
    border: 1px solid #eee;
  }
}
</style>