# React SDD 規則檔範本

> 本文件為 **React 專案專用的 SDD（Spec‑Driven Development）規則檔模板**，改寫自 Vue SDD 規則範本，適用於 **React 18+、Functional Components、Hooks、TypeScript**。
>
> 適合直接放入 GitHub Repo 作為：
>
> * `.github/react-sdd-rules.md`
> * `REACT_SDD_RULES_TEMPLATE.md`
> * `CLAUDE.md` / `.cursorrules` / Copilot Instructions

---

## 🎯 文件目的（Purpose）

本規則檔用於：

* 定義 **React 專案在 SDD 模式下的統一開發規範**
* 作為 **AI 編碼代理（ChatGPT / Copilot / Claude / Cursor）必須遵守的行為規則**
* 確保所有程式碼皆以「**Spec 為唯一真理來源**」
* 降低誤解、重構成本與不可預期行為

---

## 🧩 適用範圍（Scope）

本規則適用於：

* React 18 以上版本
* Functional Components + React Hooks
* TypeScript（`strict: true`）
* SPA / CSR / 部分 SSR（Next.js 可延伸使用）

不適用於：

* Class Components
* 非 React 技術棧

---

## 🧾 專案基本資訊（Project Meta）

> 實際專案請填寫清楚，AI 需以此為前提生成程式碼

* 專案名稱：
* React 版本：
* 建置工具：Vite / CRA / Next.js
* 語言：TypeScript
* UI Library（如有）：
* State Management：Context / Redux / Zustand / Recoil
* API 通訊：fetch / axios
* 測試工具：Jest / React Testing Library / Vitest

---

## 🤖 AI 行為規則（AI Rules）

### ✅ AI **必須遵守（MUST）**

* 僅依照 **Spec 描述的需求** 實作功能
* 僅修改使用者指定的檔案 / component
* 若 Spec 不完整或有歧義，**必須先提出問題**
* 所有行為改變 → **先更新 Spec，再更新程式碼**
* 回傳程式碼前，需確認符合本規則檔

### ❌ AI **禁止行為（MUST NOT）**

* 不可自行新增未在 Spec 定義的 props / state / side‑effects
* 不可重構或修改無關的既有程式碼
* 不可將 implementation details 寫入 Spec
* 不可假設需求、UX 或業務邏輯

---

## 🧠 SDD 核心原則（Spec‑Driven Development）

1. **Spec First**：任何程式碼之前，必須先有 Spec
2. **Spec 是唯一真理來源（Single Source of Truth）**
3. **Spec 描述 What / Why，不描述 How**
4. **Code 永遠服從 Spec**
5. **Spec 變更 = 行為變更**

### 衝突處理優先序

1. Spec 與程式碼衝突 → 改程式碼
2. Spec 不完整 → 補 Spec
3. Spec 與技術限制衝突 → 回報並討論

---

## 📂 Spec 撰寫位置規範

Spec 可以存在於以下位置之一：

* Component 檔案內（推薦）
* `specs/*.md`
* `.specify/specs/*.md`

**Spec 必須為 Markdown 格式**。

---

## 🧩 Component Spec 區塊規範

每個 React Component **必須包含一段 `<spec>` 區塊**：

```md
<spec lang="md">
# ComponentName

## Purpose
說明此 Component 存在的目的

## Props
- title: string — 顯示標題
- onSubmit: (data) => void — 提交行為

## State
- isLoading: boolean — 載入狀態

## Behavior
- 初始顯示 title
- loading 時顯示 spinner

## Interaction
- 點擊按鈕 → 呼叫 onSubmit

## Edge Cases
- 無 props → 顯示 fallback
</spec>
```

### Spec 撰寫規則

* 不可包含 JSX / TS / JS 程式碼
* 不可描述實作方式（hooks / library）
* 必須可被非工程人員理解

---

## ⚛️ React 程式碼規範（Implementation Rules）

### Component 基本規則

* 僅使用 **Functional Components**
* 僅使用 **Hooks**（禁止 Class Components）
* 每個檔案只 export 一個 Component
* Component 使用 `PascalCase`

### Props / State

* Props 必須定義 TypeScript interface
* State 不得重複 props 可推導資料
* 禁止使用 `any`

---

## 🧱 Component 結構範例

```tsx
/**
 * UserCard.tsx
 */
import React from "react";

interface UserCardProps {
  name: string;
}

export function UserCard({ name }: UserCardProps) {
  return <div>{name}</div>;
}
```

---

## 🔁 State 與 Side Effects 規範

* `useEffect` 僅用於副作用
* 不可在 render 中呼叫 API
* 所有 async 行為需處理：

  * loading
  * success
  * error

---

## 🪝 Custom Hooks 規範

* Hooks 檔名必須為 `useXxx.ts`
* 每個 hook 必須有 JsDoc 說明用途
* Hook 不可依賴 UI

```ts
/**
 * useFetchUser
 * 負責取得使用者資料
 */
export function useFetchUser() {}
```

---

## 🧪 測試規範（Testing Rules）

* 每個主要 Component 必須有測試
* 測試案例必須來自 Spec 的 Behavior / Edge Cases
* 使用 React Testing Library

測試應驗證：

* 正常流程
* 錯誤狀態
* 邊界條件

---

## 🔄 開發流程（SDD Workflow）

1. 撰寫 / 更新 Spec
2. Review Spec
3. 撰寫測試（Test First）
4. 實作 Component
5. 測試通過
6. Review & Merge

---

## 📦 與工具整合建議

* GitHub Copilot → copilot instructions
* Claude / Cursor → rules / memory file
* Spec‑Kit → `.specify/templates` 依據

---

## ✅ 檢查清單（Checklist）

提交 PR 前請確認：

* [ ] Spec 已更新
* [ ] Spec 與程式碼一致
* [ ] 無未定義行為
* [ ] 測試涵蓋 Spec

---

## 📜 最終聲明

> **任何不符合 Spec 的程式碼都視為錯誤實作。**
> Spec 永遠優先於程式碼。

---

**END OF REACT SDD RULES TEMPLATE**
