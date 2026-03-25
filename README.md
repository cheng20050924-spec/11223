import React, { useState, useEffect } from 'react';
import { MapPin, BookOpen, Music, Zap, Sparkles, Github, Instagram, Mail, ChevronDown } from 'lucide-react';

export default function App() {
  const [isVisible, setIsVisible] = useState(false);
  const [activeHobby, setActiveHobby] = useState(null);

  // 進入網站時的載入動畫
  useEffect(() => {
    setIsVisible(true);
  }, []);

  return (
    <div className="min-h-screen bg-slate-900 text-white font-sans overflow-x-hidden selection:bg-pink-500 selection:text-white relative">
      {/* 自訂 CSS 動畫 */}
      <style dangerouslySetInnerHTML={{__html: `
        @keyframes gradientBG {
          0% { background-position: 0% 50%; }
          50% { background-position: 100% 50%; }
          100% { background-position: 0% 50%; }
        }
        .animate-gradient-bg {
          background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
          background-size: 400% 400%;
          animation: gradientBG 15s ease infinite;
        }
        @keyframes float {
          0% { transform: translateY(0px); }
          50% { transform: translateY(-20px); }
          100% { transform: translateY(0px); }
        }
        .animate-float {
          animation: float 4s ease-in-out infinite;
        }
        @keyframes float-delayed {
          0% { transform: translateY(0px); }
          50% { transform: translateY(-15px); }
          100% { transform: translateY(0px); }
        }
        .animate-float-delayed {
          animation: float-delayed 5s ease-in-out infinite 1s;
        }
      `}} />

      {/* 動態背景層 */}
      <div className="fixed inset-0 z-0 animate-gradient-bg opacity-40"></div>
      
      {/* 裝飾性光球 */}
      <div className="fixed top-20 left-20 w-64 h-64 bg-purple-500 rounded-full mix-blend-multiply filter blur-3xl opacity-50 animate-float"></div>
      <div className="fixed bottom-20 right-20 w-72 h-72 bg-pink-500 rounded-full mix-blend-multiply filter blur-3xl opacity-50 animate-float-delayed"></div>

      {/* 主要內容區 */}
      <main className="relative z-10 max-w-5xl mx-auto px-6 py-20 flex flex-col items-center justify-center min-h-screen">
        
        {/* Hero 區塊 */}
        <div className={`flex flex-col items-center text-center transition-all duration-1000 transform ${isVisible ? 'translate-y-0 opacity-100' : 'translate-y-10 opacity-0'}`}>
          <div className="relative mb-8">
            <div className="w-40 h-40 md:w-48 md:h-48 rounded-full border-4 border-white/30 p-2 backdrop-blur-sm animate-float">
              <img 
                src="https://api.dicebear.com/7.x/micah/svg?seed=YuCheng&backgroundColor=transparent" 
                alt="陳昱丞 Avatar" 
                className="w-full h-full rounded-full bg-gradient-to-br from-indigo-500 to-purple-600 object-cover"
              />
            </div>
            <div className="absolute -bottom-2 -right-2 bg-yellow-400 text-slate-900 text-sm font-bold px-3 py-1 rounded-full shadow-lg transform rotate-12 flex items-center gap-1 hover:scale-110 transition-transform">
              <Sparkles size={14} /> 20歲
            </div>
          </div>

          <h1 className="text-5xl md:text-7xl font-extrabold tracking-tight mb-4 drop-shadow-lg">
            嗨！我是 <span className="text-transparent bg-clip-text bg-gradient-to-r from-yellow-300 to-pink-400">陳昱丞</span>
          </h1>
          <p className="text-xl md:text-2xl text-gray-200 font-medium mb-8 max-w-2xl leading-relaxed">
            一個充滿熱情的大學生，喜歡在工業管理的邏輯與生活的藝術中尋找平衡。
          </p>

          <div className="flex gap-4 mb-16">
            <a href="#" className="p-3 bg-white/10 hover:bg-white/20 rounded-full backdrop-blur-md transition-colors border border-white/20 hover:scale-110 transform">
              <Instagram size={24} />
            </a>
            <a href="#" className="p-3 bg-white/10 hover:bg-white/20 rounded-full backdrop-blur-md transition-colors border border-white/20 hover:scale-110 transform">
              <Github size={24} />
            </a>
            <a href="#" className="p-3 bg-white/10 hover:bg-white/20 rounded-full backdrop-blur-md transition-colors border border-white/20 hover:scale-110 transform">
              <Mail size={24} />
            </a>
          </div>

          <ChevronDown className="animate-bounce text-white/50 mb-12" size={32} />
        </div>

        {/* 資訊卡片區塊 */}
        <div className={`w-full grid grid-cols-1 md:grid-cols-2 gap-8 transition-all duration-1000 delay-300 transform ${isVisible ? 'translate-y-0 opacity-100' : 'translate-y-10 opacity-0'}`}>
          
          {/* 學歷卡片 */}
          <div className="bg-white/10 backdrop-blur-lg border border-white/20 p-8 rounded-3xl hover:-translate-y-2 transition-transform duration-300 shadow-xl group">
            <div className="flex items-center gap-4 mb-6">
              <div className="p-4 bg-blue-500/20 rounded-2xl text-blue-300 group-hover:bg-blue-500 group-hover:text-white transition-colors">
                <BookOpen size={32} />
              </div>
              <div>
                <h2 className="text-2xl font-bold">目前就讀</h2>
                <p className="text-blue-300 font-medium">Education</p>
              </div>
            </div>
            <div className="space-y-4">
              <div className="flex items-start gap-3">
                <MapPin className="text-pink-400 mt-1 shrink-0" size={20} />
                <div>
                  <h3 className="text-xl font-bold">國立屏東科技大學</h3>
                  <p className="text-gray-300">National Pingtung University of Science and Technology</p>
                </div>
              </div>
              <div className="ml-8 p-4 bg-black/20 rounded-xl border border-white/5">
                <p className="text-lg font-semibold text-yellow-300">工業管理系 (Industrial Management)</p>
                <p className="text-gray-400">大學二年級</p>
                <p className="text-sm text-gray-300 mt-2">學習如何優化系統、提升效率，並將管理思維應用在日常生活中。</p>
              </div>
            </div>
          </div>

          {/* 興趣卡片 */}
          <div className="bg-white/10 backdrop-blur-lg border border-white/20 p-8 rounded-3xl hover:-translate-y-2 transition-transform duration-300 shadow-xl group">
             <div className="flex items-center gap-4 mb-6">
              <div className="p-4 bg-pink-500/20 rounded-2xl text-pink-300 group-hover:bg-pink-500 group-hover:text-white transition-colors">
                <Sparkles size={32} />
              </div>
              <div>
                <h2 className="text-2xl font-bold">興趣愛好</h2>
                <p className="text-pink-300 font-medium">Hobbies & Passions</p>
              </div>
            </div>

            <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
              {/* 吉他 */}
              <div 
                className={`p-5 rounded-2xl cursor-pointer transition-all duration-300 border ${activeHobby === 'guitar' ? 'bg-indigo-500/40 border-indigo-400 scale-105' : 'bg-black/20 border-white/5 hover:bg-black/40'}`}
                onClick={() => setActiveHobby(activeHobby === 'guitar' ? null : 'guitar')}
              >
                <div className="flex justify-between items-center mb-3">
                  <Music className={activeHobby === 'guitar' ? 'text-indigo-300 animate-bounce' : 'text-gray-400'} size={28} />
                  <span className="text-2xl">🎸</span>
                </div>
                <h3 className="text-lg font-bold mb-1">彈吉他</h3>
                <p className={`text-sm text-gray-300 transition-all ${activeHobby === 'guitar' ? 'block' : 'hidden sm:block'}`}>
                  音樂是我的靈魂充電站。喜歡指尖撥動琴弦的感覺，享受沉浸在旋律中的寧靜時光。
                </p>
              </div>

              {/* 羽球 */}
              <div 
                className={`p-5 rounded-2xl cursor-pointer transition-all duration-300 border ${activeHobby === 'badminton' ? 'bg-orange-500/40 border-orange-400 scale-105' : 'bg-black/20 border-white/5 hover:bg-black/40'}`}
                onClick={() => setActiveHobby(activeHobby === 'badminton' ? null : 'badminton')}
              >
                <div className="flex justify-between items-center mb-3">
                  <Zap className={activeHobby === 'badminton' ? 'text-orange-300 animate-pulse' : 'text-gray-400'} size={28} />
                  <span className="text-2xl">🏸</span>
                </div>
                <h3 className="text-lg font-bold mb-1">打羽球</h3>
                <p className={`text-sm text-gray-300 transition-all ${activeHobby === 'badminton' ? 'block' : 'hidden sm:block'}`}>
                  球場上的極速對決！熱愛殺球的快感與奔跑流汗的舒暢，是我釋放壓力的最佳方式。
                </p>
              </div>
            </div>
            <p className="text-xs text-center text-gray-400 mt-4 italic">
              * 點擊興趣卡片看看！
            </p>
          </div>

        </div>

      </main>
      
      {/* 頁尾 */}
      <footer className="relative z-10 text-center py-6 text-gray-400 text-sm border-t border-white/10 bg-black/20 backdrop-blur-md">
        <p>© {new Date().getFullYear()} Yu-Cheng Chen. All rights reserved.</p>
        <p className="mt-1 flex items-center justify-center gap-1">
          Made with <span className="text-red-500 animate-pulse">❤️</span> in NPUST
        </p>
      </footer>
    </div>
  );
}
