FROM node:18-alpine

# 建立專案目錄
WORKDIR /app

# 安裝依賴
COPY package*.json ./
RUN npm install

# 複製原始碼
COPY . .

# Build TypeScript
RUN npm run build

# 開放你的 server port（你說是 4000）
EXPOSE 4000

# 啟動 Express 後端
CMD ["node", "dist/index.js"]
