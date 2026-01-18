# photobooth-project11a3-cvaimport { useState } from "react";

export default function TetPhotoboothWeb() {
  const [step, setStep] = useState("home");
  const [layout, setLayout] = useState(4);
  const layouts = [2, 3, 4, 5, 6];

  return (
    <div className="min-h-screen bg-gradient-to-b from-red-200 via-pink-100 to-yellow-100 text-gray-800">
      {/* Header */}
      <header className="p-4 text-center">
        <h1 className="text-2xl md:text-3xl font-bold text-red-600">📸 Photobooth Project of Class 11A3</h1>
        <p className="text-sm md:text-base">Chu Van An High School – Chu Van An Tết Festival</p>
      </header>

      {/* HOME */}
      {step === "home" && (
        <main className="flex flex-col items-center gap-6 px-4">
          <div className="bg-white/80 rounded-3xl shadow-xl p-6 max-w-md w-full text-center">
            <h2 className="text-xl font-semibold mb-2">🎊 Chào mừng lễ hội Tết CVA 🎊</h2>
            <p className="text-sm mb-4">
              Tự thiết kế khung ảnh Tết độc quyền – chỉ có tại lễ hội Chu Văn An
            </p>
            <button
              onClick={() => setStep("editor")}
              className="bg-red-500 hover:bg-red-600 text-white px-6 py-3 rounded-full shadow"
            >
              Bắt đầu thiết kế khung ảnh
            </button>
          </div>

          <div className="text-xs text-gray-600">🌸 Vui nhộn – Cute – Pastel – Đậm chất Tết học đường 🌸</div>
        </main>
      )}

      {/* EDITOR */}
      {step === "editor" && (
        <main className="px-4 pb-10 flex flex-col items-center gap-6">
          {/* chọn layout */}
          <div className="flex gap-2 flex-wrap justify-center">
            {layouts.map((n) => (
              <button
                key={n}
                onClick={() => setLayout(n)}
                className={`px-4 py-2 rounded-xl text-sm shadow ${layout === n ? "bg-red-500 text-white" : "bg-white"}`}
              >
                {n} ảnh
              </button>
            ))}
          </div>

          {/* photobooth frame */}
          <div className="bg-white border-[10px] border-red-300 rounded-3xl p-4 w-[260px] shadow-2xl">
            <div
              className="grid gap-3"
              style={{ gridTemplateRows: `repeat(${layout}, minmax(0, 1fr))` }}
            >
              {Array.from({ length: layout }).map((_, i) => (
                <div
                  key={i}
                  className="bg-gray-200 rounded-xl flex items-center justify-center text-xs text-gray-500"
                >
                  Ảnh {i + 1}
                </div>
              ))}
            </div>

            <div className="mt-3 text-center text-xs text-red-500 font-semibold">
              Xuân Chu Văn An – 11A3
            </div>
          </div>

          {/* tools */}
          <div className="bg-white/90 rounded-2xl shadow p-4 max-w-md w-full">
            <h3 className="font-semibold mb-2">🎨 Trang trí khung ảnh</h3>

            <p className="text-xs mb-1">Sticker Tết:</p>
            <div className="flex gap-2 flex-wrap text-xl mb-3">
              {['🌸','🌼','🧧','🏮','✨','💖','🎆','🐍'].map(s => (
                <span key={s} className="cursor-pointer">{s}</span>
              ))}
            </div>

            <p className="text-xs mb-1">Thêm chữ:</p>
            <input
              placeholder="Ghi lời chúc Tết, tên bạn bè..."
              className="w-full border rounded-xl px-3 py-2 text-sm"
            />
          </div>

          <div className="flex gap-3">
            <button
              onClick={() => setStep("home")}
              className="px-4 py-2 rounded-full bg-gray-200 text-sm"
            >
              ← Trang chủ
            </button>
            <button className="px-4 py-2 rounded-full bg-yellow-400 text-sm shadow">
              Xuất ảnh để in
            </button>
          </div>

          <p className="text-[10px] text-gray-500 text-center">
            Photobooth Project of Class 11A3 – Chu Van An High School
          </p>
        </main>
      )}
    </div>
  );
}
