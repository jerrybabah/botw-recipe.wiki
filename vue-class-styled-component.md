## 기존 vue 스타일 컴포넌트 vs 클래스 스타일 컴포넌트

**공통적으로 .vue 파일 내에서 <script> 태그 안에 컴포넌트 객체를 기입**

```html
<template>

</template>

<script lang="ts">
// 여기에 코드 입력
</script>

<style>

</style>
```

**기존 vue 스타일**

```tsx
export default {
  name: 'ComponentName',
  components: {
    Child,
  },
  data() {
    return {
      num: 1,
    };
  },
  props: {
    propA: {
      type: String,
      required: true,
    },
  },
  computed: {
    squared() {
      return this.num * this.num;
    },
  },
  methods: {
    hello() {
      return 'hello';
    },
  },
}
```

**클래스 스타일**

```tsx
import { Component, Prop, Vue } from 'vue-property-decorator';

// Component 데코레이터를 붙여야 함.
// Vue 클래스를 상속받아야 함.
// Component 데코레이터 팩토리에 인자를 넣을 수 있는데 기존 방식과 동일한 인자를 쓸 수 있다.
@Component({
  components: {
    Child,
  },		
})
export default class ComponentName extends Vue {
  // 프로퍼티는 data의 역할을 함
  private num: number = 1;

  // Prop 데코레이터를 붙이면 props의 역할을 함
  @Prop() private propA!: string

  // getter는 watch의 역할을 함
  get squared() {
    return this.num * this.num;
  }

  // 메소드는 methods의 역할을 함
  private hello() {
    return 'hello';
  }
}
```

## vue property decorator

- 가장 기본적으로 [vue-class-component](https://class-component.vuejs.org/) 모듈이 있고 [vue-property-decorator](https://www.npmjs.com/package/vue-property-decorator) 모듈이 이 모듈을 확장함
- vue property decorator에서 기본적으로 Component, Prop, Vue 데코레이터를 활용할 수 있음
- 더 다양한 활용법은 [공식 문서](https://www.npmjs.com/package/vue-property-decorator) 참고