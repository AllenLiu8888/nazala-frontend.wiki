# Structure

src/
  ├── pages/                 # 页面目录
  │   ├── screen/           # 大屏幕页面
  │   │   ├── HomePage.jsx         # 首页
  │   │   ├── GameLobby.jsx        # 扫码加入大厅
  │   │   ├── GameIntro.jsx        # 游戏介绍
  │   │   ├── GameDashboard.jsx    # 游戏主界面
  │   │   ├── GameOver.jsx         # 游戏结束页
  │   │   └── components/          # 大屏专用组件
  │   └── mobile/           # 手机端页面
  │       ├── JoinPage.jsx         # 加入游戏页
  │       ├── VotingPage.jsx       # 投票页面
  │       ├── WaitingPage.jsx      # 等待页面
  │       └── components/          # 手机专用组件
  ├── components/           # 全局共享组件
  │   ├── shared/          # 两端共用组件
  │   └── ui/              # 基础UI组件
  ├── context/             # 全局状态
  │   └── GameContext.jsx
  ├── utils/               # 工具函数
  │   ├── constants.js
  │   └── deviceDetection.js
  └── data/                # 数据
      └── mockData.js