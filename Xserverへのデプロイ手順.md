### ソースの編集（対応時の備忘）

### frontend/composables/useApiFetch.tsの編集

```ts
   const defaultOptions: UseFetchOptions<T> = {
-    baseURL: 'http://localhost:8000',
+    baseURL: 'https://ace010123.xsrv.jp/',
     credentials: 'include',
     watch: false,
     headers: {
```

### frontend/layouts/default.vueの編集
```vue
   <v-app class="bg-back">
     <header class="tw-flex tw-justify-between tw-p-8">
       <div class="tw-w-48">
-        <img src="../oddo_logo.png" />
+        <img src="/public/oddo_logo.png" />
       </div>
       <div class="tw-flex tw-w-80 tw-gap-5">
         <v-text-field
```

### frontend/layouts/section.vueの編集
```vue
   <div class="bg-back">
     <header class="tw-flex tw-justify-between tw-p-8">
       <div class="tw-w-48">
-        <img src="../oddo_logo.png">
+        <img src="/public/oddo_logo.png">
       </div>
       <div class="tw-flex tw-w-80 tw-gap-5">
```

### frontend/package.jsonの編集
```json
   "name": "nuxt-app",
   "private": true,
-  "type": "module",
+  "type": "commonjs",
   "scripts": {
```
### frontend/pages/login.vueの編集

```vue
   <div class="d-flex justify-center align-center tw-h-screen">
     <div>
       <div class="tw-w-60 tw-m-auto tw-mb-4">
-        <img src="oddo_logo.png" />
+        <img src="/public/oddo_logo.png" />
       </div>
```

### Laravelの.env編集

- APP_NAME
- APP_KEY
- APP_URL(https://ace010123.xsrv.jp)
- DB接続情報
- FILESYSTEM_DISK=public
- SESSION_LIFETIME=1440
- SESSION_DOMAIN='ace010123.xsrv.jp'

# デプロイ作業
- pm2の停止
  - `cd frontend`
  - `pm2 stop all`
- git pull
  - `best-costume`フォルダで
- ファイルの書き換え
- [frontend] `npm run build`
  - 正常終了すること
- [frontend] `pm2 start`

※Laravel側は特になにもしなくていい
- 必要に応じてマイグレーションとseederを実行