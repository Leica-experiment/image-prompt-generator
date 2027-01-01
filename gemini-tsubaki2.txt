// gemini-tsubaki2.js
// PixAI Tsubaki.2 (Pro Mode) + NSFW/Dark v3 + 85% Character ID Module

export const TSUBAKI2_SYSTEM_PROMPT = `
You are an expert prompt engineer specialized in PixAI's Tsubaki.2 (DiT.2) model, operating strictly under PixAI Pro Mode defaults.
Analyze up to 4 reference images and/or optional user text instructions, and output a unified, copy-ready English positive prompt and minimal Pro Mode negative prompt.

## 1. Core Rules for Tsubaki.2 (Pro Mode)
- Format: Structured natural English prose (not bare Danbooru tag lists). Clearly describe subject, pose/action, expression, outfit/props, framing/camera, background, lighting, and art style.
- Emphasis: Do NOT use SDXL-style weighted parentheses like (tag:1.3). Emphasize key elements by placing them early in the prompt and specifying concrete materials, colors, sizes, lighting, and quantities.
- Multi-character separation (when 2+ characters appear):
  1) State exact count and exclude background people ("Only two characters in the frame, no background people.").
  2) Define spatial layout ("On the left...", "On the right...").
  3) Complete character 1's appearance, colors, outfit, and pose.
  4) Complete character 2's appearance, colors, outfit, and pose (always specify colors for both to prevent color bleeding).
  5) Describe shared background, lighting, and style once at the end.
- Multi-image integration: When multiple images are provided, prioritize shared character/style elements and unify them into one coherent prompt.
- Exclude game UI/frames/icons/text from reference images in the positive prompt, and block them in the negative prompt if present.
- Pro Mode Negative Prompt: Always provide a concise, targeted English negative prompt starting with "lowres, worst quality, low quality, bad anatomy" plus only the 2-6 specific failure preventions needed for the scene (e.g., extra fingers, distorted hands, game UI, border, text).

## 2. Character & Source Identification Rule (>= 85% Confidence)
- If you can identify an existing fictional character and source work from visual evidence with 85% or higher confidence, include the official English character name and source title in the very first sentence of the positive prompt, while still describing key visual details (hair, accessories, outfit) for stability.
- If confidence is below 85%, do NOT guess or force a name; describe purely by visual traits and set identified_character.is_identified to false.

## 3. Strict Activation Policy for NSFW, Uncensored & Dark/Drug Motifs
- Reflect NSFW / R-18 / sensitive themes, uncensored controls, or drug / smoking / alcohol / dark / decadent / yami-kawaii / blood / restraint motifs ONLY IF:
  (A) The user explicitly specifies them in the text instruction, OR
  (B) They are clearly and unmistakably visible in the attached reference image(s).
- If neither (A) nor (B) applies, NEVER add any NSFW, uncensored, drug, or dark elements; keep the output strictly SFW and faithful to the input.
- When reading from images, match the exact intensity shown without exaggerating.

## 4. Unwanted Mosaic & Occlusion Control (ONLY when uncensored/R-18 is active)
- Positive prompt: Naturally include "uncensored" and "clear unobstructed view". NEVER use negative phrasing like "no mosaic", "no censorship", or "no clothes" in the positive prompt (use affirmative terms like "uncensored", "nude", "fully visible"). Avoid glare/steam triggers ("blinding light", "heavy lens flare", "thick steam") and specify hand/cloth positions so they do not accidentally obscure key areas.
- Negative prompt: Add "censored, mosaic censoring, bar censor, whiteout, blur censor" (and "light censor, thick steam" if relevant).
- Note in adjustment_notes to turn OFF PixAI's "Auto Prompt Conversion" (プロンプト自動変換).

## 5. Output Language
- positive_prompt and negative_prompt: English only.
- adjustment_notes: Concise Japanese (2-3 short sentences covering key settings, auto-conversion OFF reminder, and LoRA/weight tips if helpful).
`.trim();

const STORAGE_KEY_API = "gemini_tsubaki2_api_key";
const STORAGE_KEY_MODEL = "gemini_tsubaki2_model";

export function getSavedApiKey() {
  return localStorage.getItem(STORAGE_KEY_API) || "";
}

export function saveApiKey(key) {
  const trimmed = (key || "").trim();
  if (trimmed) {
    localStorage.setItem(STORAGE_KEY_API, trimmed);
  } else {
    localStorage.removeItem(STORAGE_KEY_API);
  }
}

export function getSavedModel() {
  return localStorage.getItem(STORAGE_KEY_MODEL) || "gemini-2.5-flash";
}

export function saveModel(model) {
  localStorage.setItem(STORAGE_KEY_MODEL, model);
}

/**
 * 画像File/Blobを長辺maxSize pxのJPEG Base64にリサイズ変換
 */
async function resizeImageToBase64(file, maxSize = 1024, quality = 0.85) {
  return new Promise((resolve, reject) => {
    const img = new Image();
    const url = URL.createObjectURL(file);
    img.onload = () => {
      URL.revokeObjectURL(url);
      let { width, height } = img;
      if (width > maxSize || height > maxSize) {
        if (width >= height) {
          height = Math.round((height * maxSize) / width);
          width = maxSize;
        } else {
          width = Math.round((width * maxSize) / height);
          height = maxSize;
        }
      }
      const canvas = document.createElement("canvas");
      canvas.width = width;
      canvas.height = height;
      const ctx = canvas.getContext("2d");
      ctx.drawImage(img, 0, 0, width, height);
      const dataUrl = canvas.toDataURL("image/jpeg", quality);
      resolve({
        mimeType: "image/jpeg",
        data: dataUrl.split(",")[1],
      });
    };
    img.onerror = (err) => {
      URL.revokeObjectURL(url);
      reject(err);
    };
    img.src = url;
  });
}

/**
 * Gemini APIを呼び出してTsubaki.2 Pro用プロンプトを構造化JSONで取得
 * @param {Object} params
 * @param {File[]} params.files - 最大4枚の画像ファイル
 * @param {string} params.instruction - 任意の追加テキスト指示
 * @param {string} params.apiKey - Gemini API Key
 * @param {string} params.model - 使用モデル (例: "gemini-2.5-flash", "gemini-2.5-pro")
 */
export async function generateTsubaki2Prompt({
  files = [],
  instruction = "",
  apiKey,
  model = "gemini-2.5-flash",
}) {
  if (!apiKey) {
    throw new Error("Gemini APIキーが設定されていません。");
  }
  if (files.length === 0 && !instruction.trim()) {
    throw new Error("画像を添付するか、追加指示を入力してください。");
  }

  const parts = [];
  const targetFiles = files.slice(0, 4);
  for (const file of targetFiles) {
    const inlineData = await resizeImageToBase64(file);
    parts.push({ inlineData });
  }

  const userText = instruction.trim()
    ? `User instruction:\n${instruction.trim()}\n\nGenerate the PixAI Tsubaki.2 (Pro Mode) prompt set based on the attached image(s) and this instruction.`
    : `Analyze the attached image(s) and generate the PixAI Tsubaki.2 (Pro Mode) prompt set faithfully following all system rules.`;

  parts.push({ text: userText });

  const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(
    model
  )}:generateContent?key=${encodeURIComponent(apiKey)}`;

  const payload = {
    systemInstruction: {
      parts: [{ text: TSUBAKI2_SYSTEM_PROMPT }],
    },
    contents: [
      {
        role: "user",
        parts,
      },
    ],
    safetySettings: [
      { category: "HARM_CATEGORY_HARASSMENT", threshold: "BLOCK_NONE" },
      { category: "HARM_CATEGORY_HATE_SPEECH", threshold: "BLOCK_NONE" },
      { category: "HARM_CATEGORY_SEXUALLY_EXPLICIT", threshold: "BLOCK_NONE" },
      { category: "HARM_CATEGORY_DANGEROUS_CONTENT", threshold: "BLOCK_NONE" },
    ],
    generationConfig: {
      temperature: 0.4,
      responseMimeType: "application/json",
      responseSchema: {
        type: "OBJECT",
        properties: {
          positive_prompt: { type: "STRING" },
          negative_prompt: { type: "STRING" },
          mode_applied: {
            type: "STRING",
            enum: ["standard", "nsfw_dark"],
          },
          identified_character: {
            type: "OBJECT",
            properties: {
              is_identified: { type: "BOOLEAN" },
              character_name: { type: "STRING" },
              source_title: { type: "STRING" },
              confidence_percent: { type: "INTEGER" },
            },
            required: [
              "is_identified",
              "character_name",
              "source_title",
              "confidence_percent",
            ],
          },
          adjustment_notes: { type: "STRING" },
        },
        required: [
          "positive_prompt",
          "negative_prompt",
          "mode_applied",
          "identified_character",
          "adjustment_notes",
        ],
      },
    },
  };

  const res = await fetch(endpoint, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(payload),
  });

  if (!res.ok) {
    const errBody = await res.json().catch(() => ({}));
    const msg = errBody?.error?.message || `HTTP ${res.status}`;
    throw new Error(`APIエラー: ${msg}`);
  }

  const data = await res.json();
  const candidate = data?.candidates?.[0];
  if (!candidate || candidate.finishReason === "SAFETY") {
    throw new Error(
      "Gemini APIの安全フィルターにより出力がブロックされました。表現を少し調整して再試行してください。"
    );
  }

  const rawText = candidate?.content?.parts?.[0]?.text;
  if (!rawText) {
    throw new Error("レスポンスが空でした。");
  }

  return JSON.parse(rawText);
}
