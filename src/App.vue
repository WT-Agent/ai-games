<template>
  <div class="app-container static-games-container">
    <!-- 成功提示 -->
    <div v-if="copied" class="top-success-toast">
      已成功复制到剪贴板
    </div>

    <header>
      <h1>{{ appTitle }}</h1>
      <p>智能 AI 游戏引擎中心 · 探索未来的交互娱乐世界</p>
    </header>

    <!-- 顶置游戏大厅导航 -->
    <main class="main-content-panel">
      <section class="glass-card games-lobby-panel">
        <h2 class="panel-section-title">AI 智能游戏大厅</h2>
        <p class="panel-section-desc">欢迎来到人工智能游戏实验室。在这里，AI不仅是你的对手，更是世界的创造者、剧本的演绎者与剧情的引路人。点击下方游戏体验未来的娱乐生态。</p>

        <div class="games-grid">
          <div 
            v-for="(game, index) in gamesData" 
            :key="index"
            class="game-card"
          >
            <div class="game-card-header">
              <span class="game-badge">{{ game.genre }}</span>
              <h3>{{ game.name }}</h3>
            </div>
            <p class="game-desc">{{ game.desc }}</p>
            <div class="game-features">
              <strong>游戏特色：</strong>
              <div class="feature-tag-group">
                <span v-for="(feat, fIdx) in game.features" :key="fIdx" class="feature-tag">
                  {{ feat }}
                </span>
              </div>
            </div>
            <div class="game-card-action">
              <a :href="game.url" target="_blank" rel="noopener noreferrer" class="action-btn-sm-link">
                开始游戏
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- 游戏开发与设计指南 -->
      <section class="glass-card dev-guide-panel">
        <h2 class="panel-section-title">AI 游戏设计原则</h2>
        <div class="guide-grid">
          <div class="guide-item">
            <h4>动态生成剧情 (Dynamic Narrative)</h4>
            <p>打破预设的脚本分支，AI根据玩家的每一个输入，实时生成流畅、合理的剧情反馈，让每个玩家拥有独一无二的游玩故事。</p>
          </div>
          <div class="guide-item">
            <h4>智能体对齐 (Agent Alignment)</h4>
            <p>游戏中的NPC不再是死板的对话机，他们有自己的性格设定、行事逻辑与暗线任务，通过多轮对话即可展现逼真的社会学关系。</p>
          </div>
        </div>
      </section>
    </main>

    <!-- 底部隐私与服务条款链接 -->
    <footer class="footer-links">
      <button class="footer-link-btn" @click="showPrivacy = true">Privacy Policy</button>
      <button class="footer-link-btn" @click="showTerms = true">Terms of Service</button>
      <button class="footer-link-btn" @click="showContact = true">Contact Us</button>
      <a href="https://api.wuxian.xyz/sign-up?aff=OyRY" target="_blank" rel="noopener noreferrer" class="footer-link-btn">API 平台</a>
    </footer>

    <!-- 隐私政策弹窗 -->
    <div v-if="showPrivacy" class="modal-overlay" @click.self="showPrivacy = false">
      <div class="modal-content">
        <h3>Privacy Policy</h3>
        <div class="modal-text-content modal-scroll-area">
          <p>我们非常重视您的隐私。智能游戏大厅为纯静态导航页面，本身不收集、不上传任何个人敏感信息或浏览记录。</p>
          <p>具体的游戏数据收集与处理，请参阅各个子游戏站点的隐私政策声明。</p>
        </div>
        <button class="modal-btn" @click="showPrivacy = false">关闭</button>
      </div>
    </div>

    <!-- 服务条款弹窗 -->
    <div v-if="showTerms" class="modal-overlay" @click.self="showTerms = false">
      <div class="modal-content">
        <h3>Terms of Service</h3>
        <div class="modal-text-content modal-scroll-area">
          <p>欢迎访问 AI 游戏大厅。本站为静态导航站，主要用于链接和展示我们旗下的各种生成式 AI 游戏项目。</p>
          <p>玩家在参与具体 AI 对战和冒险游戏时，应遵守当地法律法规，严禁利用 AI 对话功能生成有害、侵权或违规的文本内容。</p>
        </div>
        <button class="modal-btn" @click="showTerms = false">关闭</button>
      </div>
    </div>

    <!-- 联系我们弹窗 -->
    <div v-if="showContact" class="modal-overlay" @click.self="showContact = false">
      <div class="modal-content contact-modal-content">
        <h3>Contact Us</h3>
        <div class="modal-text-content contact-card-body">
          <p>如果您在使用过程中遇到任何问题，或有合作意向，可以通过以下方式联系我们：</p>
          <div class="contact-qr-container">
            <div class="contact-qr-card">
              <img :src="weixinImg" alt="微信交流" class="contact-qr-img" />
              <span class="contact-qr-label">微信交流</span>
            </div>
            <div class="contact-qr-card">
              <img :src="dingtalkImg" alt="钉钉联系" class="contact-qr-img" />
              <span class="contact-qr-label">钉钉联系</span>
            </div>
          </div>
          <p class="contact-email">反馈邮箱: <span style="color: var(--primary-color);">us@wuxian.xyz</span></p>
        </div>
        <button class="modal-btn" @click="showContact = false">关闭</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import weixinImg from '../asset/weixin.png';
import dingtalkImg from '../asset/dingtalk.png';

const appTitle = ref('AI 智能游戏中心');
const copied = ref(false);
const showPrivacy = ref(false);
const showTerms = ref(false);
const showContact = ref(false);

const gamesData = [
  {
    name: "文字冒险游戏 (AI Adventure)",
    genre: "文字角色扮演",
    desc: "沉浸式文字冒险世界。AI扮演世界主宰（DM），根据你的行动抉择，动态拓展地图、生成随机遭遇与分支主线剧情。",
    features: ["无限自由度", "实时跑团", "暗黑神话背景"],
    url: "https://adventure.wuxian.xyz/"
  },
  {
    name: "智能博弈下棋 (AI Chess)",
    genre: "策略博弈",
    desc: "配备高智能深度博弈引擎的对战系统。提供多种难度等级，从入门教学到大师对决，随时检验你的全局思维与算力。",
    features: ["多难度适配", "实时胜率评估", "战局复盘指导"],
    url: "https://chess.wuxian.xyz/"
  },
  {
    name: "侦探剧本杀 (AI Murder)",
    genre: "悬疑解谜",
    desc: "AI 扮演案发现场的嫌疑人与证人。你需要扮演硬核刑侦警探，通过自由对话与审讯，抽丝剥茧还原真相，抓出凶手。",
    features: ["高拟真对话", "物证线索链", "案情评测打分"],
    url: "https://murder.wuxian.xyz/"
  }
];
</script>

<style scoped>
.static-games-container {
  max-width: 960px !important;
}

.main-content-panel {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.panel-section-title {
  font-size: 1.4rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  color: var(--text-primary);
}

.panel-section-desc {
  color: var(--text-secondary);
  font-size: 0.88rem;
  margin-bottom: 1.5rem;
  line-height: 1.6;
}

.games-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.25rem;
}

@media (min-width: 768px) {
  .games-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.game-card {
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.04);
  border-radius: 12px;
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  transition: all 0.2s ease;
}

.game-card:hover {
  background: rgba(255, 255, 255, 0.04);
  border-color: rgba(99, 102, 241, 0.2);
  transform: translateY(-2px);
}

.game-card-header {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.game-card-header h3 {
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--text-primary);
}

.game-badge {
  font-size: 0.7rem;
  align-self: flex-start;
  background: rgba(168, 85, 247, 0.1);
  color: #c084fc;
  border: 1px solid rgba(168, 85, 247, 0.2);
  padding: 1px 6px;
  border-radius: 4px;
}

.game-desc {
  font-size: 0.82rem;
  color: var(--text-secondary);
  line-height: 1.5;
  flex-grow: 1;
}

.game-features {
  font-size: 0.78rem;
  border-top: 1px solid rgba(255, 255, 255, 0.04);
  padding-top: 0.6rem;
}

.feature-tag-group {
  display: flex;
  flex-wrap: wrap;
  gap: 0.3rem;
  margin-top: 0.3rem;
}

.feature-tag {
  font-size: 0.7rem;
  background: rgba(255, 255, 255, 0.05);
  color: var(--text-secondary);
  padding: 1px 5px;
  border-radius: 4px;
}

.game-card-action {
  border-top: 1px solid rgba(255, 255, 255, 0.04);
  padding-top: 0.6rem;
}

.action-btn-sm-link {
  display: block;
  text-align: center;
  text-decoration: none;
  background: var(--primary-gradient);
  color: #fff;
  font-size: 0.8rem;
  font-weight: 600;
  padding: 6px 12px;
  border-radius: 6px;
  transition: all 0.2s ease;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.15);
}

.action-btn-sm-link:hover {
  box-shadow: 0 4px 16px rgba(99, 102, 241, 0.35);
  transform: translateY(-1px);
}

/* 游戏设计指南 */
.guide-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.25rem;
  margin-top: 1rem;
}

@media (min-width: 768px) {
  .guide-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

.guide-item h4 {
  font-size: 0.95rem;
  font-weight: 600;
  color: #a5b4fc;
  margin-bottom: 0.4rem;
}

.guide-item p {
  font-size: 0.82rem;
  color: var(--text-secondary);
  line-height: 1.5;
}
</style>
