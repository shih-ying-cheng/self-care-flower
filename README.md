# 自我照顧全餐｜GitHub Pages 班級連線版

1. 在 Firebase 專案建立 Web App 和 Realtime Database。Authentication 啟用「匿名」與「電子郵件／密碼」，在 Users 建立教師帳號並複製 UID。
2. 用 Web App 的 firebaseConfig 填好 config.js。把教師 UID 填到 config.js，並替換 database.rules.json 中所有 REPLACE_WITH_TEACHER_UID。
3. 在 Realtime Database 的 Rules 發布規則。若沿用其他課程的 Firebase 專案，只把 selfCareTime 節點合併到原規則的 rules 底下，保留原課程規則，並確認原本根層沒有授予全站讀寫的規則。使用獨立專案可避免互相影響。
4. 上傳 index.html、config.js、.nojekyll 到 GitHub 儲存庫。Settings → Pages → Deploy from a branch，選 main 和 /(root)。教師密碼及學生座號請留在 Firebase，勿放入 GitHub。
5. 老師登入、選班級、開放填答。每組一台平板，輸入班級與組別後填組員座號。填完四片時間花瓣送出，教師可逐組公布或撤下。作品牆只對該班已加入的小組及教師開放。
6. 同一班的回答會保存在資料庫。下次要重做同班活動，可先備份，再於 Firebase 主控台清除該班節點（selfCareTime／班級），避免混入上次作品。重新連線請用原平板同一瀏覽器。

四瓣版使用新的 selfCareTime 節點，原五瓣版資料可保留在原節點。
