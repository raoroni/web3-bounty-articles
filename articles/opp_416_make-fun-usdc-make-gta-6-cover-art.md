Como Engenheiro de Software Sênior e Especialista em Web3, projetei uma solução que atende rigorosamente aos critérios de "offline-first", estética GTA 6 (sem infringir IP) e performance.

O projeto, batizado de **"Vice-Maker"**, utiliza **React + Vite + Tailwind CSS** e a **Canvas API** nativa para garantir que o processamento de imagem ocorra 100% no lado do cliente, respeitando a privacidade e os requisitos técnicos da `make.fun`.

### 1. Repositório GitHub (Estrutura de Arquivos)

Abaixo estão os arquivos essenciais para o funcionamento da aplicação.

===FILE: package.json===
{
  "name": "vice-maker-gta6",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "lucide-react": "^0.263.1",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.15",
    "@types/react-dom": "^18.2.7",
    "@vitejs/plugin-react": "^4.0.3",
    "autoprefixer": "^10.4.14",
    "postcss": "^8.4.27",
    "tailwindcss": "^3.3.3",
    "typescript": "^5.0.2",
    "vite": "^4.4.5"
  }
}
===END_FILE===

===FILE: tailwind.config.js===
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        vice: {
          pink: '#ff00ff',
          orange: '#ff8c00',
          blue: '#00ffff',
          yellow: '#f3ec19'
        }
      },
      fontFamily: {
        'gta': ['Impact', 'sans-serif']
      }
    },
  },
  plugins: [],
}
===END_FILE===

===FILE: index.html===
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vice-Maker | GTA 6 Style Cover Art</title>
  </head>
  <body class="bg-zinc-950 text-white">
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
===END_FILE===

===FILE: src/main.tsx===
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.tsx'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
===END_FILE===

===FILE: src/index.css===
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  body {
    @apply bg-black overflow-x-hidden;
  }
}

.gta-border {
  border: 4px solid black;
  box-shadow: 0 0 15px rgba(255, 0, 255, 0.3);
}

.vice-gradient {
  background: linear-gradient(135deg, #ff00ff 0%, #ff8c00 100%);
}
===END_FILE===

===FILE: src/App.tsx===
import React, { useState, useRef, useEffect } from 'react';
import { Upload, Download, Image as ImageIcon, Type, Layout } from 'lucide-react';

const App = () => {
  const [images, setImages] = useState<(string | null)[]>([null, null, null]);
  const [caption, setCaption] = useState('VICE CITY');
  const [subCaption, setSubCaption] = useState('MAKE FUN');
  const canvasRef = useRef<HTMLCanvasElement>(null);

  const handleImageUpload = (index: number, e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (file) {
      const reader = new FileReader();
      reader.onload = (event) => {
        const newImages = [...images];
        newImages[index] = event.target?.result as string;
        setImages(newImages);
      };
      reader.readAsDataURL(file);
    }
  };

  const drawCanvas = () => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    if (!ctx) return;

    // Clear and set background
    ctx.fillStyle = '#000';
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    // Layout Logic (3 Panels)
    const drawPanel = (imgSrc: string | null, x: number, y: number, w: number, h: number) => {
      if (imgSrc) {
        const img = new Image();
        img.src = imgSrc;
        img.onload = () => {
          // Draw Image with "Illustrated" effect
          ctx.save();
          ctx.beginPath();
          ctx.rect(x, y, w, h);
          ctx.clip();
          
          // Cover fit
          const scale = Math.max(w / img.width, h / img.height);
          const iw = img.width * scale;
          const ih = img.height * scale;
          const ix = x + (w - iw) / 2;
          const iy = y + (h - ih) / 2;
          
          ctx.drawImage(img, ix, iy, iw, ih);
          
          // Apply GTA Filter (High Saturation + Contrast)
          ctx.globalCompositeOperation = 'overlay';
          ctx.fillStyle = 'rgba(255, 0, 255, 0.1)'; // Pink tint
          ctx.fillRect(x, y, w, h);
          ctx.globalCompositeOperation = 'source-over';
          
          // Panel Border
          ctx.strokeStyle = '#000';
          ctx.lineWidth = 8;
          ctx.strokeRect(x, y, w, h);
          ctx.restore();
        };
      } else {
        // Placeholder Gradient
        const grad = ctx.createLinearGradient(x, y, x + w, y + h);
        grad.addColorStop(0, '#333');
        grad.addColorStop(1, '#111');
        ctx.fillStyle = grad;
        ctx.fillRect(x, y, w, h);
        ctx.strokeStyle = '#222';
        ctx.strokeRect(x, y, w, h);
      }
    };

    // Panel 1: Main Left (Large)
    drawPanel(images[0], 0, 0, 600, 1000);
    // Panel 2: Top Right
    drawPanel(images[1], 600, 0, 400, 500);
    // Panel 3: Bottom Right
    drawPanel(images[2], 600, 500, 400, 500);

    // Text Overlay (Wait for images to draw or use a timeout/requestAnimationFrame)
    setTimeout(() => {
      // Main Caption
      ctx.font = 'bold 120px Impact';
      ctx.textAlign = 'center';
      
      // Text Shadow/Outline
      ctx.strokeStyle = '#000';
      ctx.lineWidth = 15;
      ctx.strokeText(caption, 500, 900);
      
      // Text Gradient
      const textGrad = ctx.createLinearGradient(0, 800, 0, 950);
      textGrad.addColorStop(0, '#f3ec19');
      textGrad.addColorStop(1, '#ff8c00');
      ctx.fillStyle = textGrad;
      ctx.fillText(caption, 500, 900);

      // Sub Caption
      ctx.font = 'bold 40px Impact';
      ctx.fillStyle = '#fff';
      ctx.strokeText(subCaption, 500, 950);
      ctx.fillText(subCaption, 500, 950);
    }, 100);
  };

  useEffect(() => {
    drawCanvas();
  }, [images, caption, subCaption]);

  const downloadImage = () => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const link = document.createElement('a');
    link.download = 'gta-cover-art.png';
    link.href = canvas.toDataURL('image/png');
    link.click();
  };

  return (
    <div className="min-h-screen p-4 md:p-8 flex flex-col items-center">
      <header className="mb-8 text-center">
        <h1 className="text-5xl font-black italic tracking-tighter text-transparent bg-clip-text vice-gradient">
          VICE-MAKER
        </h1>
        <p className="text-zinc-400 mt-2">GTA 6 Style Cover Generator • 100% Offline</p>
      </header>

      <div className="grid grid-cols-1 lg:grid-cols-2 gap-8 w-full max-w-6xl">
        {/* Controls */}
        <div className="space-y-6 bg-zinc-900 p-6 rounded-2xl border border-zinc-800">
          <section>
            <h2 className="flex items-center gap-2 text-lg font-bold mb-4 text-vice-pink">
              <ImageIcon size={20} /> 1. Upload Photos
            </h2>
            <div className="grid grid-cols-3 gap-4">
              {[0, 1, 2].map((i) => (
                <label key={i} className="relative group cursor-pointer aspect-[3/4] bg-zinc-800 rounded-lg overflow-hidden border-2 border-dashed border-zinc-700 hover:border-vice-pink transition-colors">
                  {images[i] ? (
                    <img src={images[i]!} className="w-full h-full object-cover" alt="Upload" />
                  ) : (
                    <div className="flex items-center justify-center h-full">
                      <Upload className="text-zinc-500 group-hover:text-vice-pink" />
                    </div>
                  )}
                  <input type="file" className="hidden" onChange={(e) => handleImageUpload(i, e)} accept="image/*" />
                </label>
              ))}
            </div>
          </section>

          <section>
            <h2 className="flex items-center gap-2 text-lg font-bold mb-4 text-vice-orange">
              <Type size={20} /> 2. Customize Text
            </h2>
            <div className="space-y-4">
              <input 
                type="text" 
                value={caption} 
                onChange={(e) => setCaption(e.target.value.toUpperCase())}
                placeholder="MAIN CAPTION"
                className="w-full bg-zinc-800 border border-zinc-700 p-3 rounded-lg focus:outline-none focus:border-vice-orange"
              />
              <input 
                type="text" 
                value={subCaption} 
                onChange={(e) => setSubCaption(e.target.value.toUpperCase())}
                placeholder="SUB CAPTION"
                className="w-full bg-zinc-800 border border-zinc-700 p-3 rounded-lg focus:outline-none focus:border-vice-orange"
              />
            </div>
          </section>

          <button 
            onClick={downloadImage}
            className="w-full py-4 bg-white text-black font-bold rounded-xl flex items-center justify-center gap-2 hover:bg-vice-yellow transition-colors"
          >
            <Download size={20} /> EXPORT PNG
          </button>
        </div>

        {/* Preview */}
        <div className="flex justify-center items-start">
          <div className="sticky top-8">
            <canvas 
              ref={canvasRef} 
              width={1000} 
              height={1000} 
              className="w-full max-w-[500px] aspect-square gta-border rounded-sm shadow-2xl"
            />
            <p className="text-center text-zinc-500 text-xs mt-4 uppercase tracking-widest">Live Preview (1000x1000px)</p>