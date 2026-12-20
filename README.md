# 資安競賽學習

密碼保護的每日資安競賽（CTF）學習網站，部署於 GitHub Pages。https://jerrychiisrich.github.io/ctf-learning/

- 課程內容以 ECDH P-256 + HKDF + AES-GCM 加密存放，repo 內只有密文。
- 密碼由使用者在瀏覽器首次設定頁自設，私鑰以該密碼經 PBKDF2（600,000 次）+ AES-GCM 加密；密碼不離開瀏覽器。
- 每日新課程以公鑰加密推送，不需要密碼。

狀態：等待首次設定完成後啟用課程加密與每日更新。
