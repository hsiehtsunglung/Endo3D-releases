# Endo3D

從牙科 CBCT 抽出單顆牙齒，做成**半透明牙齒＋分色髓腔與根管**的 3D 模型（互動 HTML、GLB、STL，以及可在 3D Slicer 編修的場景）。

## 下載安裝

到 [Releases](https://github.com/hsiehtsunglung/Endo3D-releases/releases/latest) 下載 `Endo3D-Setup-<版本>-Windows-x64.exe`，雙擊安裝。

- Windows 10／11 64 位元，不需系統管理員權限，安裝到 `%LOCALAPPDATA%\Programs\Endo3D`。
- 安裝檔已內含 Python 執行環境、所有套件與 AI 模型，**安裝後不需網路也能使用**；安裝後約佔 3 GB。
- 內含的是 CPU 版運算：第一步 AI 分牙每份影像約 5–10 分鐘，之後重做根管不必再等。
- 安裝檔沒有程式碼簽章，Windows SmartScreen 可能會跳出警告，按「其他資訊 → 仍要執行」。

## 更新

開啟 Endo3D 時會自動檢查並下載新版，下載完成後詢問是否重新啟動安裝；選「否」則下次開啟時自動安裝。

## 注意

- **僅供研究與教學，非醫療器材，不可作為診斷依據。**
- CBCT 看不到比約兩個體素還細的根管：模型上沒有 MB2，不代表沒有 MB2，判讀請以原始切面為準。
- 影像全程在本機處理，不會上傳。

本 repo 只放安裝檔與更新清單，不含原始碼。牙齒分割使用 [TotalSegmentator](https://github.com/wasserth/TotalSegmentator)（Apache-2.0）的 teeth 模型，3D 檢視使用 three.js（MIT）。
