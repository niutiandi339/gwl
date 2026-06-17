
git clone https://github.com/gwl/xiaoliuren.git
cd xiaoliuren
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>小六壬占卜 - 在线占卜系统</title>
    <meta name="description" content="小六壬在线占卜，传统智慧，掌中乾坤。免费在线占卜，解读运势。">
    <meta name="keywords" content="小六壬,占卜,算命,运势,在线占卜">
    <link rel="stylesheet" href="style.css">
    <!-- 添加 favicon -->
    <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🔮</text></svg>">
</head>
<body>
    <div class="container">
        <header>
            <h1>🔮 小六壬占卜</h1>
            <p class="subtitle">传统智慧，掌中乾坤</p>
        </header>

        <div class="main-content">
            <!-- 输入区域 -->
            <div class="input-section">
                <h2>请输入农历日期和时间</h2>
                
                <!-- 时间选择模式切换 -->
                <div class="mode-switch">
                    <button class="mode-btn active" onclick="switchMode('manual')">手动选择</button>
                    <button class="mode-btn" onclick="switchMode('auto')">使用当前时间</button>
                </div>

                <div id="manualInput" class="input-group">
                    <div class="input-field">
                        <label for="month">农历月份</label>
                        <select id="month">
                            <option value="1">正月</option>
                            <option value="2">二月</option>
                            <option value="3">三月</option>
                            <option value="4">四月</option>
                            <option value="5">五月</option>
                            <option value="6">六月</option>
                            <option value="7">七月</option>
                            <option value="8">八月</option>
                            <option value="9">九月</option>
                            <option value="10">十月</option>
                            <option value="11">十一月</option>
                            <option value="12">十二月</option>
                        </select>
                    </div>
                    <div class="input-field">
                        <label for="day">农历日期</label>
                        <select id="day">
                            <!-- 动态生成1-30 -->
                        </select>
                    </div>
                    <div class="input-field">
                        <label for="hour">时辰</label>
                        <select id="hour">
                            <option value="0">子时 (23:00-01:00)</option>
                            <option value="2">丑时 (01:00-03:00)</option>
                            <option value="4">寅时 (03:00-05:00)</option>
                            <option value="6">卯时 (05:00-07:00)</option>
                            <option value="8">辰时 (07:00-09:00)</option>
                            <option value="10">巳时 (09:00-11:00)</option>
                            <option value="12">午时 (11:00-13:00)</option>
                            <option value="14">未时 (13:00-15:00)</option>
                            <option value="16">申时 (15:00-17:00)</option>
                            <option value="18">酉时 (17:00-19:00)</option>
                            <option value="20">戌时 (19:00-21:00)</option>
                            <option value="22">亥时 (21:00-23:00)</option>
                        </select>
                    </div>
                </div>

                <div class="button-group">
                    <button onclick="startDivine()" class="btn btn-primary">
                        <span>✨ 开始占卜</span>
                    </button>
                    <button onclick="shareResult()" class="btn btn-share" id="shareBtn" style="display: none;">
                        <span>📤 分享结果</span>
                    </button>
                </div>
            </div>

            <!-- 加载动画 -->
            <div id="loading" class="loading-section" style="display: none;">
                <div class="loading-spinner"></div>
                <p>正在推算中...</p>
            </div>

            <!-- 结果区域 -->
            <div id="result" class="result-section" style="display: none;">
                <!-- 动态加载结果 -->
            </div>
        </div>

        <!-- 历史记录 -->
        <div class="history-section">
            <h3>📋 历史记录</h3>
            <div id="historyList" class="history-list">
                <p class="no-history">暂无历史记录</p>
            </div>
        </div>

        <footer>
            <p>© 2024 小六壬在线占卜 | 仅供娱乐参考 | 传统智慧，现代传承</p>
            <div class="footer-links">
                <a href="#" onclick="showAbout()">关于小六壬</a>
                <a href="#" onclick="showHelp()">使用帮助</a>
            </div>
        </footer>
    </div>

    <!-- 关于弹窗 -->
    <div id="aboutModal" class="modal" style="display: none;">
        <div class="modal-content">
            <span class="close" onclick="closeModal('aboutModal')">&times;</span>
            <h2>关于小六壬</h2>
            <div class="modal-body">
                <p>小六壬是中国传统占卜术之一，又称"诸葛亮马前课"、"李淳风六壬时课"等。</p>
                <p>相传为三国时期诸葛亮所创，主要用于快速占卜吉凶。</p>
                <h4>六掌诀：</h4>
                <ul>
                    <li><strong>大安</strong> - 大吉，事事昌盛</li>
                    <li><strong>留连</strong> - 凶，事难成就</li>
                    <li><strong>速喜</strong> - 吉，喜事将至</li>
                    <li><strong>赤口</strong> - 凶，口舌是非</li>
                    <li><strong>小吉</strong> - 大吉，百事亨通</li>
                    <li><strong>空亡</strong> - 大凶，谋事难成</li>
                </ul>
            </div>
        </div>
    </div>

    <!-- 帮助弹窗 -->
    <div id="helpModal" class="modal" style="display: none;">
        <div class="modal-content">
            <span class="close" onclick="closeModal('helpModal')">&times;</span>
            <h2>使用帮助</h2>
            <div class="modal-body">
                <h4>如何使用：</h4>
                <ol>
                    <li>选择农历月份（正月到十二月）</li>
                    <li>选择农历日期（初一到三十）</li>
                    <li>选择时辰（子时到亥时）</li>
                    <li>点击"开始占卜"查看结果</li>
                </ol>
                <h4>注意事项：</h4>
                <ul>
                    <li>本占卜仅供娱乐参考</li>
                    <li>请使用农历日期进行计算</li>
                    <li>占卜结果会自动保存到历史记录</li>
                </ul>
            </div>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --primary: #667eea;
    --primary-dark: #764ba2;
    --success: #4caf50;
    --danger: #f44336;
    --warning: #ff9800;
    --info: #2196f3;
    --dark: #333;
    --light: #f8f9fa;
    --white: #ffffff;
    --shadow: 0 20px 60px rgba(0,0,0,0.3);
    --transition: all 0.3s ease;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
    line-height: 1.6;
}

.container {
    max-width: 800px;
    margin: 0 auto;
}

/* Header */
header {
    text-align: center;
    color: white;
    margin-bottom: 40px;
    padding-top: 40px;
    animation: fadeInDown 0.8s ease;
}

header h1 {
    font-size: 3em;
    margin-bottom: 10px;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
}

.subtitle {
    font-size: 1.2em;
    opacity: 0.9;
}

/* Main Content */
.main-content {
    background: var(--white);
    border-radius: 20px;
    box-shadow: var(--shadow);
    overflow: hidden;
    animation: fadeInUp 0.8s ease;
}

/* Input Section */
.input-section {
    padding: 40px;
    background: var(--light);
}

.input-section h2 {
    color: var(--dark);
    margin-bottom: 30px;
    text-align: center;
    font-size: 1.5em;
}

/* Mode Switch */
.mode-switch {
    display: flex;
    justify-content: center;
    margin-bottom: 30px;
    background: #e0e0e0;
    border-radius: 30px;
    padding: 4px;
}

.mode-btn {
    flex: 1;
    padding: 10px 20px;
    border: none;
    background: transparent;
    color: #666;
    cursor: pointer;
    border-radius: 26px;
    transition: var(--transition);
    font-size: 14px;
    font-weight: 500;
}

.mode-btn.active {
    background: var(--white);
    color: var(--primary);
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

/* Input Group */
.input-group {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
    margin-bottom: 30px;
}

.input-field {
    display: flex;
    flex-direction: column;
}

.input-field label {
    margin-bottom: 8px;
    color: #555;
    font-weight: 500;
    font-size: 14px;
}

.input-field select {
    padding: 12px 16px;
    border: 2px solid #e0e0e0;
    border-radius: 12px;
    font-size: 16px;
    background: var(--white);
    transition: var(--transition);
    cursor: pointer;
    appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' fill='%23666' viewBox='0 0 16 16'%3E%3Cpath d='M8 11L3 6h10l-5 5z'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 12px center;
}

.input-field select:hover {
    border-color: #bbb;
}

.input-field select:focus {
    outline: none;
    border-color: var(--primary);
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

/* Buttons */
.button-group {
    display: flex;
    justify-content: center;
    gap: 15px;
    flex-wrap: wrap;
}

.btn {
    padding: 14px 30px;
    border: none;
    border-radius: 12px;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: var(--transition);
    display: inline-flex;
    align-items: center;
    gap: 8px;
}

.btn-primary {
    background: linear-gradient(135deg, var(--primary), var(--primary-dark));
    color: white;
    box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(102, 126, 234, 0.5);
}

.btn-primary:active {
    transform: translateY(0);
}

.btn-share {
    background: #25D366;
    color: white;
}

.btn-share:hover {
    background: #20bd5a;
    transform: translateY(-2px);
}

/* Loading Animation */
.loading-section {
    padding: 60px 40px;
    text-align: center;
}

.loading-spinner {
    width: 50px;
    height: 50px;
    border: 4px solid #f3f3f3;
    border-top: 4px solid var(--primary);
    border-radius: 50%;
    margin: 0 auto 20px;
    animation: spin 1s linear infinite;
}

.loading-section p {
    color: #666;
    font-size: 16px;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}

/* Result Section */
.result-section {
    padding: 40px;
}

.result-card {
    border-left: 5px solid;
    padding: 30px;
    background: var(--light);
    border-radius: 10px;
}

.result-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
}

.result-header h2 {
    color: var(--dark);
    font-size: 1.8em;
}

.result-type {
    padding: 8px 20px;
    border-radius: 25px;
    font-weight: bold;
    font-size: 14px;
    text-transform: uppercase;
}

.result-type.good {
    background: var(--success);
    color: white;
}

.result-type.bad {
    background: var(--danger);
    color: white;
}

.result-name {
    text-align: center;
    margin: 20px 0;
}

.name-text {
    font-size: 3em;
    font-weight: bold;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
}

.result-details {
    background: var(--white);
    padding: 20px;
    border-radius: 10px;
    margin-bottom: 20px;
}

.detail-row {
    display: flex;
    padding: 12px 0;
    border-bottom: 1px solid #e0e0e0;
}

.detail-row:last-child {
    border-bottom: none;
}

.label {
    font-weight: 600;
    color: #555;
    min-width: 100px;
}

.value {
    color: var(--dark);
    flex: 1;
}

.interpretation {
    background: var(--white);
    padding: 20px;
    border-radius: 10px;
    margin-bottom: 20px;
}

.interpretation h3 {
    color: var(--dark);
    margin-bottom: 15px;
    font-size: 1.3em;
    padding-bottom: 10px;
    border-bottom: 2px solid #e0e0e0;
}

.interpretation-content p {
    margin-bottom: 12px;
    line-height: 1.8;
    color: #555;
}

.interpretation-content strong {
    color: var(--dark);
}

.process {
    background: var(--white);
    padding: 20px;
    border-radius: 10px;
    margin-bottom: 20px;
}

.process h3 {
    color: var(--dark);
    margin-bottom: 15px;
    font-size: 1.3em;
    padding-bottom: 10px;
    border-bottom: 2px solid #e0e0e0;
}

.process-steps {
    display: flex;
    flex-direction: column;
    gap: 15px;
}

.step {
    display: flex;
    align-items: flex-start;
    gap: 15px;
    padding: 10px;
    background: #f8f9fa;
    border-radius: 8px;
}

.step-number {
    width: 40px;
    height: 40px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--primary), var(--primary-dark));
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    font-size: 18px;
    flex-shrink: 0;
}

.step-content {
    flex: 1;
}

.step-title {
    font-weight: 600;
    color: var(--dark);
    margin-bottom: 5px;
}

.step-desc {
    color: #666;
    font-size: 14px;
}

.input-info {
    background: var(--white);
    padding: 20px;
    border-radius: 10px;
    text-align: center;
}

.input-info h3 {
    color: var(--dark);
    margin-bottom: 10px;
}

.input-info p {
    color: #666;
    font-size: 16px;
}

/* History Section */
.history-section {
    margin-top: 30px;
    background: var(--white);
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    padding: 30px;
    animation: fadeInUp 1s ease;
}

.history-section h3 {
    color: var(--dark);
    margin-bottom: 20px;
    font-size: 1.3em;
}

.history-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.history-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px;
    background: var(--light);
    border-radius: 10px;
    transition: var(--transition);
    cursor: pointer;
}

.history-item:hover {
    background: #e8e8e8;
    transform: translateX(5px);
}

.history-item .time {
    color: #666;
    font-size: 14px;
}

.history-item .result-name {
    font-weight: bold;
    font-size: 18px;
    margin: 0;
}

.history-item .result-type {
    padding: 4px 12px;
    font-size: 12px;
}

.no-history {
    text-align: center;
    color: #999;
    padding: 20px;
}

/* Footer */
footer {
    text-align: center;
    color: white;
    margin-top: 40px;
    padding: 20px;
    opacity: 0.8;
}

.footer-links {
    margin-top: 10px;
}

.footer-links a {
    color: white;
    text-decoration: none;
    margin: 0 15px;
    opacity: 0.9;
    cursor: pointer;
}

.footer-links a:hover {
    text-decoration: underline;
    opacity: 1;
}

/* Modal */
.modal {
    display: none;
    position: fixed;
    z-index: 1000;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0,0,0,0.5);
    animation: fadeIn 0.3s ease;
}

.modal-content {
    background-color: var(--white);
    margin: 10% auto;
    padding: 30px;
    border-radius: 20px;
    width: 90%;
    max-width: 500px;
    position: relative;
    animation: slideIn 0.3s ease;
}

.close {
    position: absolute;
    right: 20px;
    top: 20px;
    font-size: 28px;
    font-weight: bold;
    color: #aaa;
    cursor: pointer;
    width: 30px;
    height: 30px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    transition: var(--transition);
}

.close:hover {
    color: var(--dark);
    background: #f0f0f0;
}

.modal-body {
    margin-top: 20px;
}

.modal-body h4 {
    color: var(--dark);
    margin: 15px 0 10px;
}

.modal-body p, .modal-body li {
    color: #555;
    margin-bottom: 8px;
    line-height: 1.8;
}

.modal-body ul, .modal-body ol {
    padding-left: 20px;
}

/* Animations */
@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes fadeInDown {
    from {
        opacity: 0;
        transform: translateY(-30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes slideIn {
    from {
        opacity: 0;
        transform: translateY(-50px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* Responsive Design */
@media (max-width: 768px) {
    body {
        padding: 10px;
    }
    
    header {
        padding-top: 20px;
        margin-bottom: 20px;
    }
    
    header h1 {
        font-size: 2em;
    }
    
    .input-section,
    .result-section {
        padding: 20px;
    }
    
    .input-group {
        grid-template-columns: 1fr;
    }
    
    .button-group {
        flex-direction: column;
    }
    
    .btn {
        width: 100%;
        justify-content: center;
    }
    
    .result-name .name-text {
        font-size: 2em;
    }
    
    .result-card {
        padding: 20px;
    }
    
    .modal-content {
        margin: 20% auto;
        width: 95%;
        padding: 20px;
    }
}

@media (max-width: 480px) {
    header h1 {
        font-size: 1.5em;
    }
    
    .subtitle {
        font-size: 1em;
    }
    
    .result-header {
        flex-direction: column;
        gap: 10px;
        text-align: center;
    }
    
    .detail-row {
        flex-direction: column;
        gap: 5px;
    }
    
    .label {
        min-width: auto;
    }
}
// 小六壬占卜核心类
class XiaoLiuRen {
    constructor() {
        this.positions = [
            {
                name: "大安",
                index: 1,
                type: "吉",
                color: "#4CAF50",
                element: "木",
                direction: "东方",
                beast: "青龙",
                description: "身不动时，五行属木，颜色青色，方位东方。临青龙，谋事主一、五、七。",
                interpretation: {
                    summary: "大吉之兆，凡事可为，谋事可成。",
                    suitable: "求职、求婚、出行、交易、开业",
                    caution: "保持现状，不宜急进",
                    lost_items: "失物不远，仔细寻找",
                    health: "病者主无妨",
                    travel: "行人身未动"
                }
            },
            {
                name: "留连",
                index: 2,
                type: "凶",
                color: "#2196F3",
                element: "水",
                direction: "北方",
                beast: "玄武",
                description: "卒未归时，五行属水，颜色黑色，方位北方。临玄武，凡谋事主二、八、十。",
                interpretation: {
                    summary: "凶兆，凡事拖延难成，需耐心等待。",
                    suitable: "静待时机，不宜躁进",
                    caution: "防范口舌是非，谨言慎行",
                    lost_items: "失物南方见，急讨方遂心",
                    health: "注意身体健康",
                    travel: "去者未回程，出行需谨慎"
                }
            },
            {
                name: "速喜",
                index: 3,
                type: "吉",
                color: "#FF9800",
                element: "火",
                direction: "南方",
                beast: "朱雀",
                description: "人便至时，五行属火，颜色红色，方位南方。临朱雀，谋事主三、六、九。",
                interpretation: {
                    summary: "吉兆，喜事将至，万事顺遂。",
                    suitable: "求婚、求财、出行、交易",
                    caution: "把握时机，积极行动",
                    lost_items: "失物申未午，逢人路上寻",
                    health: "病者无祸侵",
                    travel: "行人有信音"
                }
            },
            {
                name: "赤口",
                index: 4,
                type: "凶",
                color: "#f44336",
                element: "金",
                direction: "西方",
                beast: "白虎",
                description: "官事凶时，五行属金，颜色白色，方位西方。临白虎，谋事主四、七、十。",
                interpretation: {
                    summary: "凶兆，口舌是非，需谨慎行事。",
                    suitable: "保守行事，避免争端",
                    caution: "谨防官非、疾病、口舌之争",
                    lost_items: "失物急去寻",
                    health: "病者出西方，注意健康",
                    travel: "行人有惊慌，出行不利"
                }
            },
            {
                name: "小吉",
                index: 5,
                type: "吉",
                color: "#9C27B0",
                element: "水",
                direction: "北方",
                beast: "六合",
                description: "人来喜时，五行属水，颜色黑色，方位北方。临六合，凡谋事主一、五、七。",
                interpretation: {
                    summary: "大吉之兆，百事亨通，诸事顺遂。",
                    suitable: "万事可为，尤其利于合作、谈判",
                    caution: "保持谦逊，感恩惜福",
                    lost_items: "失物在坤方",
                    health: "病者叩穹苍，逐渐康复",
                    travel: "行人立便至"
                }
            },
            {
                name: "空亡",
                index: 6,
                type: "凶",
                color: "#607D8B",
                element: "土",
                direction: "中央",
                beast: "勾陈",
                description: "音信稀时，五行属土，颜色黄色，方位中央。临勾陈，谋事主三、六、九。",
                interpretation: {
                    summary: "大凶之兆，谋事难成，需谨慎。",
                    suitable: "暂停计划，反思调整",
                    caution: "谨防意外、疾病、损失",
                    lost_items: "失物寻不见",
                    health: "病人逢暗鬼，需多注意",
                    travel: "行人有灾殃，不宜出行"
                }
            }
        ];
    }

    getHourNumber(hour) {
        const hourMap = {
            0: 1, 1: 1,   // 子时
            2: 2, 3: 2,   // 丑时
            4: 3, 5: 3,   // 寅时
            6: 4, 7: 4,   // 卯时
            8: 5, 9: 5,   // 辰时
            10: 6, 11: 6, // 巳时
            12: 7, 13: 7, // 午时
            14: 8, 15: 8, // 未时
            16: 9, 17: 9, // 申时
            18: 10, 19: 10, // 酉时
            20: 11, 21: 11, // 戌时
            22: 12, 23: 12  // 亥时
        };
        return hourMap[hour] || 1;
    }

    calculatePosition(startIndex, steps) {
        let position = (startIndex + steps - 1) % 6;
        if (position === 0) position = 6;
        return position;
    }

    divine(month, day, hour) {
        const monthNum = month;
        const dayNum = day;
        const hourNum = this.getHourNumber(hour);

        const monthPosition = this.calculatePosition(1, monthNum);
        const dayPosition = this.calculatePosition(monthPosition, dayNum);
        const finalPosition = this.calculatePosition(dayPosition, hourNum);

        const result = this.positions[finalPosition - 1];

        const process = {
            month: {
                number: monthNum,
                start: "大安",
                result: this.positions[monthPosition - 1].name
            },
            day: {
                number: dayNum,
                start: this.positions[monthPosition - 1].name,
                result: this.positions[dayPosition - 1].name
            },
            hour: {
                number: hourNum,
                start: this.positions[dayPosition - 1].name,
                result: result.name
            }
        };

        return { result, process };
    }
}

// 时辰名称映射
const HOUR_NAMES = {
    1: "子时 (23:00-01:00)",
    2: "丑时 (01:00-03:00)",
    3: "寅时 (03:00-05:00)",
    4: "卯时 (05:00-07:00)",
    5: "辰时 (07:00-09:00)",
    6: "巳时 (09:00-11:00)",
    7: "午时 (11:00-13:00)",
    8: "未时 (13:00-15:00)",
    9: "申时 (15:00-17:00)",
    10: "酉时 (17:00-19:00)",
    11: "戌时 (19:00-21:00)",
    12: "亥时 (21:00-23:00)"
};

// 创建占卜实例
const xlr = new XiaoLiuRen();

// 当前模式
let currentMode = 'manual';
let lastResult = null;

// 初始化日期选择器
function initDaySelect() {
    const daySelect = document.getElementById('day');
    daySelect.innerHTML = '';
    for (let i = 1; i <= 30; i++) {
        const option = document.createElement('option');
        option.value = i;
        option.textContent = `${i}日`;
        daySelect.appendChild(option);
    }
}

// 切换模式
function switchMode(mode) {
    currentMode = mode;
    const manualInput = document.getElementById('manualInput');
    const modeBtns = document.querySelectorAll('.mode-btn');
    
    modeBtns.forEach(btn => btn.classList.remove('active'));
    
    if (mode === 'manual') {
        manualInput.style.display = 'grid';
        modeBtns[0].classList.add('active');
    } else {
        manualInput.style.display = 'none';
        modeBtns[1].classList.add('active');
    }
}

// 显示加载动画
function showLoading() {
    document.getElementById('loading').style.display = 'block';
    document.getElementById('result').style.display = 'none';
}

// 隐藏加载动画
function hideLoading() {
    document.getElementById('loading').style.display = 'none';
}

// 开始占卜
function startDivine() {
    let month, day, hour;

    if (currentMode === 'manual') {
        month = parseInt(document.getElementById('month').value);
        day = parseInt(document.getElementById('day').value);
        hour = parseInt(document.getElementById('hour').value);
    } else {
        // 使用当前时间
        const now = new Date();
        month = now.getMonth() + 1; // 月份从0开始
        day = now.getDate();
        hour = now.getHours();
        
        // 如果日期超过30，限制为30
        if (day > 30) day = 30;
        if (month > 12) month = 12;
    }

    showLoading();

    // 模拟计算延迟，增加体验感
    setTimeout(() => {
        try {
            const data = xlr.divine(month, day, hour);
            const hourNumber = xlr.getHourNumber(hour);
            const hourName = HOUR_NAMES[hourNumber] || `第${hourNumber}个时辰`;

            data.input = {
                month: month,
                day: day,
                hour: hour,
                hour_name: hourName,
                hour_number: hourNumber
            };

            lastResult = data;
            displayResult(data);
            saveToHistory(data);
            hideLoading();
        } catch (error) {
            hideLoading();
            alert('占卜出错：' + error.message);
        }
    }, 1500);
}

// 显示结果
function displayResult(data) {
    const resultSection = document.getElementById('result');
    const result = data.result;
    const process = data.process;
    const input = data.input;

    resultSection.style.display = 'block';
    resultSection.innerHTML = `
        <div class="result-card" style="border-left-color: ${result.color}">
            <div class="result-header">
                <h2>占卜结果</h2>
                <span class="result-type ${result.type === '吉' ? 'good' : 'bad'}">${result.type}</span>
            </div>
            
            <div class="result-name" style="color: ${result.color}">
                <span class="name-text">${result.name}</span>
            </div>

            <div class="result-details">
                <div class="detail-row">
                    <span class="label">五行属性：</span>
                    <span class="value">${result.element}</span>
                </div>
                <div class="detail-row">
                    <span class="label">方位：</span>
                    <span class="value">${result.direction}</span>
                </div>
                <div class="detail-row">
                    <span class="label">神兽：</span>
                    <span class="value">${result.beast}</span>
                </div>
                <div class="detail-row">
                    <span class="label">简述：</span>
                    <span class="value">${result.description}</span>
                </div>
            </div>

            <div class="interpretation">
                <h3>📖 详细解读</h3>
                <div class="interpretation-content">
                    <p><strong>总体：</strong>${result.interpretation.summary}</p>
                    <p><strong>适宜：</strong>${result.interpretation.suitable}</p>
                    <p><strong>注意：</strong>${result.interpretation.caution}</p>
                    <p><strong>失物：</strong>${result.interpretation.lost_items}</p>
                    <p><strong>健康：</strong>${result.interpretation.health}</p>
                    <p><strong>出行：</strong>${result.interpretation.travel}</p>
                </div>
            </div>

            <div class="process">
                <h3>🔄 推算过程</h3>
                <div class="process-steps">
                    <div class="step">
                        <div class="step-number">1</div>
                        <div class="step-content">
                            <div class="step-title">月上起日</div>
                            <div class="step-desc">
                                从<strong>大安</strong>起初一，顺数至<strong>${input.month}月</strong>，
                                落在：<strong style="color: ${getPositionColor(process.month.result)}">${process.month.result}</strong>
                            </div>
                        </div>
                    </div>
                    <div class="step">
                        <div class="step-number">2</div>
                        <div class="step-content">
                            <div class="step-title">日上起时</div>
                            <div class="step-desc">
                                从<strong>${process.month.result}</strong>起初一，顺数至<strong>${input.day}日</strong>，
                                落在：<strong style="color: ${getPositionColor(process.day.result)}">${process.day.result}</strong>
                            </div>
                        </div>
                    </div>
                    <div class="step">
                        <div class="step-number">3</div>
                        <div class="step-content">
                            <div class="step-title">时上查掌诀</div>
                            <div class="step-desc">
                                从<strong>${process.day.result}</strong>起子时，顺数至<strong>${input.hour_name}</strong>，
                                落在：<strong style="color: ${result.color}">${result.name}</strong>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="input-info">
                <h3>📅 占卜信息</h3>
                <p>农历${input.month}月${input.day}日 ${input.hour_name}（第${input.hour_number}个时辰）</p>
            </div>
        </div>

        <div style="text-align: center; margin-top: 20px;">
            <button onclick="startDivine()" class="btn btn-primary">
                <span>🔄 重新占卜</span>
            </button>
        </div>
    `;

    // 显示分享按钮
    document.getElementById('shareBtn').style.display = 'inline-flex';

    // 滚动到结果区域
    resultSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
}

// 获取掌诀颜色
function getPositionColor(name) {
    const pos = xlr.positions.find(p => p.name === name);
    return pos ? pos.color : '#333';
}

// 保存到历史记录
function saveToHistory(data) {
    let history = JSON.parse(localStorage.getItem('xiaoliuren_history') || '[]');
    
    const record = {
        timestamp: new Date().toISOString(),
        input: data.input,
        result: {
            name: data.result.name,
            type: data.result.type,
            color: data.result.color
        }
    };
    
    history.unshift(record);
    
    // 最多保存20条记录
    if (history.length > 20) {
        history = history.slice(0, 20);
    }
    
    localStorage.setItem('xiaoliuren_history', JSON.stringify(history));
    displayHistory();
}

// 显示历史记录
function displayHistory() {
    const historyList = document.getElementById('historyList');
    const history = JSON.parse(localStorage.getItem('xiaoliuren_history') || '[]');
    
    if (history.length === 0) {
        historyList.innerHTML = '<p class="no-history">暂无历史记录</p>';
        return;
    }
    
    historyList.innerHTML = history.map((record, index) => {
        const date = new Date(record.timestamp);
        const timeStr = `${date.getMonth() + 1}/${date.getDate()} ${date.getHours()}:${String(date.getMinutes()).padStart(2, '0')}`;
        
        return `
            <div class="history-item" onclick="viewHistory(${index})">
                <span class="time">${timeStr}</span>
                <span class="result-name" style="color: ${record.result.color}; font-size: 16px;">
                    ${record.result.name}
                </span>
                <span class="result-type ${record.result.type === '吉' ? 'good' : 'bad'}" style="font-size: 12px; padding: 2px 8px;">
                    ${record.result.type}
                </span>
            </div>
        `;
    }).join('');
}

// 查看历史记录
function viewHistory(index) {
    const history = JSON.parse(localStorage.getItem('xiaoliuren_history') || '[]');
    if (history[index]) {
        // 重新计算完整结果
        const data = xlr.divine(
            history[index].input.month,
            history[index].input.day,
            history[index].input.hour
        );
        data.input = history[index].input;
        lastResult = data;
        displayResult(data);
    }
}

// 分享结果
function shareResult() {
    if (!lastResult) return;
    
    const result = lastResult.result;
    const input = lastResult.input;
    
    const shareText = `🔮 小六壬占卜结果：${result.name}（${result.type}）
📅 农历${input.month}月${input.day}日 ${input.hour_name}
📖 ${result.interpretation.summary}
✨ 在线占卜：${window.location.href}`;
    
    // 尝试使用 Web Share API
    if (navigator.share) {
        navigator.share({
            title: '小六壬占卜结果',
            text: shareText
        }).catch(() => {
            copyToClipboard(shareText);
        });
    } else {
        copyToClipboard(shareText);
    }
}

// 复制到剪贴板
function copyToClipboard(text) {
    if (navigator.clipboard) {
        navigator.clipboard.writeText(text).then(() => {
            showToast('已复制分享内容！');
        });
    } else {
        const textarea = document.createElement('textarea');
        textarea.value = text;
        document.body.appendChild(textarea);
        textarea.select();
        document.execCommand('copy');
        document.body.removeChild(textarea);
        showToast('已复制分享内容！');
    }
}

// 显示提示
function showToast(message) {
    const toast = document.createElement('div');
    toast.style.cssText = `
        position: fixed;
        top: 20px;
        left: 50%;
        transform: translateX(-50%);
        background: #333;
        color: white;
        padding: 12px 24px;
        border-radius: 25px;
        z-index: 10000;
        animation: fadeInUp 0.3s ease;
    `;
    toast.textContent = message;
    document.body.appendChild(toast);
    
    setTimeout(() => {
        toast.style.animation = 'fadeIn 0.3s ease reverse';
        setTimeout(() => document.body.removeChild(toast), 300);
    }, 2000);
}

// 显示关于弹窗
function showAbout() {
    document.getElementById('aboutModal').style.display = 'block';
}

// 显示帮助弹窗
function showHelp() {
    document.getElementById('helpModal').style.display = 'block';
}

// 关闭弹窗
function closeModal(modalId) {
    document.getElementById(modalId).style.display = 'none';
}

// 点击弹窗外部关闭
window.onclick = function(event) {
    if (event.target.classList.contains('modal')) {
        event.target.style.display = 'none';
    }
}

// 页面加载时初始化
document.addEventListener('DOMContentLoaded', function() {
    initDaySelect();
    displayHistory();
    
    // 设置默认为当前月份
    const now = new Date();
    const monthSelect = document.getElementById('month');
    if (monthSelect && now.getMonth() + 1 <= 12) {
        monthSelect.value = now.getMonth() + 1;
    }
    
    // 键盘快捷键
    document.addEventListener('keydown', function(e) {
        if (e.key === 'Enter' && e.ctrlKey) {
            startDivine();
        }
    });
});
