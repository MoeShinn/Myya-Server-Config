# myya-server-config

Cấu hình và tài nguyên (emoji, sound, icon) cho server Discord **Myya**, dùng với bot Myya qua lệnh `/build`.

Bot: https://github.com/MoeShinn/myya-discord-bot

## Dùng
Trong kênh `my-cmd` của server, gõ:

```
/build git:https://github.com/MoeShinn/myya-server-config
```

Sau này sửa file trong repo rồi push, gõ lại `/build` để áp dụng.

## Cấu trúc
```
config.json          role, kênh, bảng chọn role, lời chào...
assets/
├── icon.png         icon server (512x512)
├── emojis/          emoji_1.png ... emoji_24.png (128x128)
└── sounds/          sound soundboard (mp3, ≤5.2 giây)
```
