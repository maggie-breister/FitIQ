import { useState, useEffect } from “react”;

const STYLE = `
@import url(‘https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;1,300&family=DM+Sans:wght@300;400;500&display=swap’);

- { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: ‘DM Sans’, sans-serif; background: #faf9f7; color: #1a1a1a; }
  .app { min-height: 100vh; display: flex; flex-direction: column; }
  .header {
  padding: 28px 40px 22px; border-bottom: 1px solid #e8e4df;
  display: flex; align-items: flex-end; justify-content: space-between;
  }
  .logo { font-family: ‘Cormorant Garamond’, serif; font-size: 28px; font-weight: 300; letter-spacing: 0.04em; }
  .logo span { font-style: italic; color: #8b7355; }
  .tagline { font-size: 11px; color: #aaa; letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 4px; }
  .nav-tabs { display: flex; border: 1px solid #e8e4df; border-radius: 4px; overflow: hidden; }
  .nav-tab { padding: 9px 18px; font-size: 12px; letter-spacing: 0.04em; background: #faf9f7; border: none; cursor: pointer; color: #666; font-family: ‘DM Sans’, sans-serif; transition: all 0.2s; border-right: 1px solid #e8e4df; }
  .nav-tab:last-child { border-right: none; }
  .nav-tab.active { background: #1a1a1a; color: #fff; }
  .main { flex: 1; display: grid; grid-template-columns: 350px 1fr; min-height: calc(100vh - 98px); }
  .sidebar { border-right: 1px solid #e8e4df; padding: 32px 26px; overflow-y: auto; }
  .section-title { font-size: 10px; letter-spacing: 0.15em; text-transform: uppercase; color: #8b7355; margin-bottom: 14px; font-weight: 500; }
  .tab-group { display: flex; margin-bottom: 26px; border: 1px solid #e8e4df; border-radius: 4px; overflow: hidden; }
  .tab { flex: 1; padding: 10px; font-size: 12px; background: #faf9f7; border: none; cursor: pointer; color: #666; font-family: ‘DM Sans’, sans-serif; transition: all 0.2s; }
  .tab.active { background: #1a1a1a; color: #fff; }
  .form-group { margin-bottom: 16px; }
  label { display: block; font-size: 11px; letter-spacing: 0.08em; text-transform: uppercase; color: #666; margin-bottom: 7px; }
  input { width: 100%; padding: 11px 13px; border: 1px solid #e8e4df; background: #fff; font-family: ‘DM Sans’, sans-serif; font-size: 14px; color: #1a1a1a; border-radius: 3px; outline: none; transition: border-color 0.2s; -moz-appearance: textfield; }
  input::-webkit-outer-spin-button, input::-webkit-inner-spin-button { -webkit-appearance: none; }
  input:focus { border-color: #8b7355; }
  input::placeholder { color: #ccc; }
  .shape-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 7px; }
  .shape-btn { padding: 12px 8px; border: 1px solid #e8e4df; background: #fff; cursor: pointer; font-family: ‘DM Sans’, sans-serif; font-size: 12px; color: #666; border-radius: 3px; transition: all 0.2s; text-align: center; }
  .shape-btn.active { border-color: #1a1a1a; background: #1a1a1a; color: #fff; }
  .shape-icon { font-size: 18px; display: block; margin-bottom: 5px; }
  .tip-box { background: #f5f1ec; border-radius: 3px; padding: 12px 14px; font-size: 12px; color: #7a6a58; line-height: 1.6; margin-top: 12px; }
  .tip-box strong { display: block; margin-bottom: 4px; color: #5a4a38; font-size: 10px; letter-spacing: 0.08em; text-transform: uppercase; }
  .occasion-group { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 18px; }
  .occasion-btn { padding: 7px 12px; border: 1px solid #e8e4df; background: #fff; cursor: pointer; font-family: ‘DM Sans’, sans-serif; font-size: 12px; color: #666; border-radius: 20px; transition: all 0.2s; }
  .occasion-btn.active { border-color: #1a1a1a; background: #1a1a1a; color: #fff; }
  .budget-row { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 6px; margin-bottom: 18px; }
  .budget-btn { padding: 8px 4px; border: 1px solid #e8e4df; background: #fff; text-align: center; cursor: pointer; font-family: ‘DM Sans’, sans-serif; font-size: 11px; color: #666; border-radius: 3px; transition: all 0.2s; }
  .budget-btn.active { border-color: #8b7355; background: #8b7355; color: #fff; }
  .cta-btn { width: 100%; padding: 14px; background: #1a1a1a; color: #fff; border: none; font-family: ‘DM Sans’, sans-serif; font-size: 12px; letter-spacing: 0.12em; text-transform: uppercase; cursor: pointer; border-radius: 3px; margin-top: 20px; transition: background 0.2s; }
  .cta-btn:hover:not(:disabled) { background: #333; }
  .cta-btn:disabled { background: #ccc; cursor: not-allowed; }
  .content { padding: 36px 44px; overflow-y: auto; }
  .empty-state { display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100%; color: #ccc; text-align: center; gap: 14px; }
  .empty-icon { font-size: 44px; opacity: 0.5; }
  .empty-state p { font-size: 13px; max-width: 230px; line-height: 1.7; }
  .results-header { margin-bottom: 28px; }
  .results-header h2 { font-family: ‘Cormorant Garamond’, serif; font-size: 24px; font-weight: 300; margin-bottom: 6px; }
  .results-header p { color: #888; font-size: 13px; line-height: 1.6; }
  .recs-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 28px; }
  .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 14px; }
  .rec-card { background: #fff; border: 1px solid #e8e4df; border-radius: 4px; padding: 18px; position: relative; margin-bottom: 10px; }
  .rec-card-label { font-size: 10px; letter-spacing: 0.15em; text-transform: uppercase; color: #8b7355; margin-bottom: 8px; }
  .rec-card h3 { font-size: 14px; font-weight: 500; margin-bottom: 7px; }
  .rec-card p { font-size: 13px; color: #666; line-height: 1.7; }
  .tag-list { display: flex; flex-wrap: wrap; gap: 5px; margin-top: 10px; }
  .tag { padding: 3px 8px; background: #faf9f7; border: 1px solid #e8e4df; font-size: 11px; color: #666; border-radius: 2px; }
  .avoid-box { background: #fff; border: 1px solid #e8e4df; border-radius: 4px; padding: 16px; margin-bottom: 28px; }
  .divider { height: 1px; background: #e8e4df; margin: 28px 0; }
  .section-heading { font-family: ‘Cormorant Garamond’, serif; font-size: 20px; font-weight: 300; margin-bottom: 5px; }
  .section-sub { color: #888; font-size: 13px; margin-bottom: 18px; }
  .shop-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 28px; }
  .shop-card { background: #fff; border: 1px solid #e8e4df; border-radius: 4px; padding: 16px; display: flex; flex-direction: column; gap: 7px; text-decoration: none; color: inherit; transition: all 0.2s; position: relative; }
  .shop-card:hover { box-shadow: 0 4px 14px rgba(0,0,0,0.06); border-color: #c4b99f; }
  .retailer-badge { font-size: 10px; letter-spacing: 0.08em; text-transform: uppercase; padding: 3px 8px; border-radius: 2px; font-weight: 500; display: inline-block; }
  .badge-budget { background: #eef7ee; color: #2d7a2d; }
  .badge-mid { background: #eef2f7; color: #2d4a7a; }
  .badge-premium { background: #f7f0ee; color: #7a3d2d; }
  .shop-card h4 { font-size: 14px; font-weight: 500; }
  .shop-card p { font-size: 12px; color: #888; line-height: 1.6; }
  .shop-card-footer { display: flex; align-items: center; justify-content: space-between; margin-top: 4px; }
  .price-range { font-size: 12px; color: #8b7355; font-weight: 500; }
  .fav-btn { position: absolute; top: 12px; right: 12px; background: none; border: none; cursor: pointer; font-size: 16px; opacity: 0.3; transition: opacity 0.2s; line-height: 1; }
  .fav-btn:hover, .fav-btn.saved { opacity: 1; }
  .inspo-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
  .inspo-card { background: #fff; border: 1px solid #e8e4df; border-radius: 4px; padding: 16px; display: flex; flex-direction: column; gap: 7px; position: relative; }
  .inspo-icon { width: 32px; height: 32px; background: #faf9f7; border: 1px solid #e8e4df; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 14px; }
  .inspo-card h4 { font-size: 13px; font-weight: 500; }
  .inspo-card p { font-size: 12px; color: #888; line-height: 1.6; }
  .inspo-source { font-size: 11px; color: #8b7355; }
  .saved-section { padding: 36px 44px; }
  .saved-section h2 { font-family: ‘Cormorant Garamond’, serif; font-size: 24px; font-weight: 300; margin-bottom: 6px; }
  .saved-section > p { color: #888; font-size: 13px; margin-bottom: 24px; }
  .saved-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
  .saved-card { background: #fff; border: 1px solid #e8e4df; border-radius: 4px; padding: 18px; display: flex; flex-direction: column; gap: 7px; }
  .saved-card-top { display: flex; justify-content: space-between; align-items: flex-start; }
  .remove-btn { background: none; border: none; cursor: pointer; font-size: 18px; color: #ccc; line-height: 1; transition: color 0.2s; }
  .remove-btn:hover { color: #c0392b; }
  .empty-saved { text-align: center; padding: 60px 20px; color: #bbb; }
  .empty-saved p { font-size: 13px; margin-top: 12px; }
  .tips-section { padding: 36px 44px; }
  .tips-section h2 { font-family: ‘Cormorant Garamond’, serif; font-size: 24px; font-weight: 300; margin-bottom: 6px; }
  .tips-section > p { color: #888; font-size: 13px; margin-bottom: 24px; }
  .tips-shape-select { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 28px; }
  .tips-shape-btn { padding: 9px 16px; border: 1px solid #e8e4df; background: #fff; cursor: pointer; font-family: ‘DM Sans’, sans-serif; font-size: 13px; color: #666; border-radius: 3px; transition: all 0.2s; }
  .tips-shape-btn.active { border-color: #8b7355; background: #8b7355; color: #fff; }
  .tips-grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 14px; }
  .tips-card { background: #fff; border: 1px solid #e8e4df; border-radius: 4px; padding: 18px; }
  .tips-card h4 { font-size: 13px; font-weight: 500; margin-bottom: 10px; }
  .tips-card ul { list-style: none; }
  .tips-card ul li { font-size: 12px; color: #666; line-height: 1.7; padding: 3px 0; border-bottom: 1px solid #f0ede9; }
  .tips-card ul li:last-child { border-bottom: none; }
  .tips-card ul li::before { content: “↗ “; color: #8b7355; }
  .loading { display: flex; align-items: center; gap: 10px; color: #888; font-size: 13px; padding: 16px 0; }
  .spinner { width: 14px; height: 14px; border: 2px solid #e8e4df; border-top-color: #8b7355; border-radius: 50%; animation: spin 0.8s linear infinite; flex-shrink: 0; }
  @keyframes spin { to { transform: rotate(360deg); } }
  .error { color: #c0392b; font-size: 13px; padding: 12px; background: #fdf0ef; border-radius: 3px; }
  `;

const BODY_SHAPES = [
{ id: “hourglass”, label: “Hourglass”, icon: “⌛”, tip: “Bust and hips are roughly equal with a defined waist — the classic balanced silhouette.” },
{ id: “pear”, label: “Pear”, icon: “🍐”, tip: “Hips are wider than shoulders. Focus on balancing your upper and lower body.” },
{ id: “apple”, label: “Apple”, icon: “🍎”, tip: “Weight sits around the midsection. Empire waists and A-lines are your best friends.” },
{ id: “rectangle”, label: “Rectangle”, icon: “▭”, tip: “Bust, waist, and hips are similar widths. Create curves with belts and ruching.” },
{ id: “inverted-triangle”, label: “Inv. Triangle”, icon: “🔺”, tip: “Broad shoulders, narrower hips. Add volume below the waist to balance your frame.” },
];

const OCCASIONS = [“Casual”, “Work”, “Evening”, “Weekend”, “Formal”, “Active”];
const BUDGETS = [
{ id: “budget”, label: “Budget”, symbol: “$”, badge: “badge-budget” },
{ id: “mid”, label: “Mid-range”, symbol: “$$”, badge: “badge-mid” },
{ id: “premium”, label: “Premium”, symbol: “$$$”, badge: “badge-premium” },
];

const SHAPE_TIPS = {
hourglass: {
embrace: [“Wrap dresses”, “Belted waists”, “Fitted bodices”, “Pencil skirts”, “Bodycon styles”, “Tailored blazers”],
cuts: [“V-necklines”, “Wrap necklines”, “A-line skirts”, “Straight-leg trousers”, “Fitted blazers”, “Sweetheart necklines”],
fabrics: [“Jersey”, “Crepe”, “Silk”, “Ponte”, “Stretchy denim”, “Satin”],
avoid: [“Boxy silhouettes that hide your shape”, “Drop-waist styles”, “Shapeless oversized tops”],
},
pear: {
embrace: [“A-line skirts”, “Bootcut jeans”, “Off-shoulder tops”, “Statement necklaces”, “Structured jackets”, “Peplum tops”],
cuts: [“Boat necklines”, “Wide necklines”, “Flared trousers”, “Wrap tops”, “Bell sleeves”, “Cold-shoulder styles”],
fabrics: [“Structured fabrics on top”, “Dark denim”, “Tweed”, “Scuba”, “Matte fabrics for hips”],
avoid: [“Tight pencil skirts”, “Cargo pockets on hips”, “Low-rise bottoms”, “Clingy fabrics on lower half”],
},
apple: {
embrace: [“Empire waist dresses”, “Flowy tunics”, “Longline cardigans”, “Wide-leg trousers”, “V-necks”, “Wrap styles”],
cuts: [“Deep V-necklines”, “Empire waists”, “Surplice tops”, “Column dresses”, “Straight-cut trousers”],
fabrics: [“Chiffon”, “Georgette”, “Fluid jersey”, “Matte stretch crepe”, “Lightweight linen”],
avoid: [“Cropped tops”, “Wide horizontal belts”, “Clingy fabrics at midsection”, “Tiered waists”],
},
rectangle: {
embrace: [“Peplum tops”, “Ruffled details”, “Wrap dresses”, “Belted waists”, “Layered looks”, “Tiered skirts”],
cuts: [“Fit-and-flare”, “Peplum”, “Blouson tops”, “High-waist bottoms”, “Smocked waists”],
fabrics: [“Textured fabrics”, “Tweed”, “Jacquard”, “Ruffled chiffon”, “Broderie anglaise”, “Boucle”],
avoid: [“Straight shapeless silhouettes”, “Column dresses with no waist definition”, “Extremely oversized styles”],
},
“inverted-triangle”: {
embrace: [“Flared skirts”, “Wide-leg trousers”, “A-line styles”, “Bootcut jeans”, “Bold patterns below waist”],
cuts: [“V-necklines”, “Raglan sleeves”, “High-rise bottoms”, “Pleated trousers”, “Midi flares”],
fabrics: [“Structured fabrics on top”, “Flowing fabrics on bottom”, “Bold prints below waist”, “Ponte”],
avoid: [“Padded or puffed shoulders”, “Boat necklines”, “Horizontal stripes on top”, “Halternecks”],
},
};

const RETAILERS = {
budget: [
{ name: “H&M”, url: “https://www.hm.com”, desc: “Trendy pieces at accessible prices. Great for basics and seasonal styles.”, price: “$10–$80” },
{ name: “Zara”, url: “https://www.zara.com”, desc: “Fast fashion with a designer edge. Excellent for workwear and evening looks.”, price: “$20–$120” },
{ name: “ASOS”, url: “https://www.asos.com”, desc: “Huge range with size-inclusive options. Curated edits for every body type.”, price: “$15–$100” },
{ name: “Mango”, url: “https://shop.mango.com”, desc: “Mediterranean-inspired styles with a chic, minimalist aesthetic.”, price: “$25–$150” },
],
mid: [
{ name: “Anthropologie”, url: “https://www.anthropologie.com”, desc: “Bohemian-modern aesthetic with beautiful fabrics and unique details.”, price: “$60–$250” },
{ name: “Banana Republic”, url: “https://bananarepublic.gap.com”, desc: “Elevated workwear and smart casuals with timeless cuts.”, price: “$50–$250” },
{ name: “Reiss”, url: “https://www.reiss.com”, desc: “Contemporary British fashion, exceptional for structured pieces and occasionwear.”, price: “$80–$350” },
{ name: “& Other Stories”, url: “https://www.stories.com”, desc: “Scandi cool. Excellent fabrics, artistic prints, and understated elegance.”, price: “$40–$200” },
],
premium: [
{ name: “Net-a-Porter”, url: “https://www.net-a-porter.com”, desc: “Luxury curation across all major designers. Personal styling service available.”, price: “$200–$2000+” },
{ name: “Nordstrom”, url: “https://www.nordstrom.com”, desc: “Wide designer range with excellent return policy and personal stylists.”, price: “$100–$1500” },
{ name: “Saks Fifth Avenue”, url: “https://www.saksfifthavenue.com”, desc: “Premium designer selection with expert curation and exclusive pieces.”, price: “$150–$2000+” },
{ name: “Matches Fashion”, url: “https://www.matchesfashion.com”, desc: “Boutique-style luxury edit with emerging and established designers.”, price: “$200–$3000+” },
],
};

function getMeasurementBodyType(bust, waist, hips) {
if (!bust || !waist || !hips) return null;
const b = parseFloat(bust), w = parseFloat(waist), h = parseFloat(hips);
const waistDiff = Math.min(b, h) - w;
if (waistDiff >= 9 && Math.abs(b - h) <= 3.6) return “hourglass”;
if (h > b + 3.6) return “pear”;
if (b > h + 3.6) return “inverted-triangle”;
if (waistDiff < 7 && Math.abs(b - h) <= 3.6) return “rectangle”;
return “apple”;
}

export default function App() {
const [view, setView] = useState(“guide”);
const [inputMode, setInputMode] = useState(“measurements”);
const [measurements, setMeasurements] = useState({ bust: “”, waist: “”, hips: “”, height: “” });
const [selectedShape, setSelectedShape] = useState(null);
const [occasions, setOccasions] = useState([]);
const [budgets, setBudgets] = useState([“budget”, “mid”, “premium”]);
const [loading, setLoading] = useState(false);
const [searchLoading, setSearchLoading] = useState(false);
const [results, setResults] = useState(null);
const [shopLinks, setShopLinks] = useState([]);
const [inspo, setInspo] = useState([]);
const [error, setError] = useState(null);
const [saved, setSaved] = useState([]);
const [tipsShape, setTipsShape] = useState(“hourglass”);
const [storageReady, setStorageReady] = useState(false);

useEffect(() => {
(async () => {
try {
const r = await window.storage.get(“saved-looks”);
if (r) setSaved(JSON.parse(r.value));
} catch (_) {}
setStorageReady(true);
})();
}, []);

const persistSaved = async (items) => {
try { await window.storage.set(“saved-looks”, JSON.stringify(items)); } catch (_) {}
};

const toggleOccasion = (o) => setOccasions((p) => p.includes(o) ? p.filter((x) => x !== o) : […p, o]);
const toggleBudget = (b) => setBudgets((p) => p.includes(b) ? p.filter((x) => x !== b) : […p, b]);

const getBodyShape = () => inputMode === “shape” ? selectedShape : getMeasurementBodyType(measurements.bust, measurements.waist, measurements.hips);
const canSubmit = () => inputMode === “shape” ? !!selectedShape : !!(measurements.bust && measurements.waist && measurements.hips);

const saveItem = async (item) => {
const already = saved.find((s) => s.id === item.id);
const next = already ? saved.filter((s) => s.id !== item.id) : [{ …item, savedAt: new Date().toISOString() }, …saved];
setSaved(next);
await persistSaved(next);
};

const isSaved = (id) => saved.some((s) => s.id === id);

const fetchAll = async () => {
setLoading(true);
setError(null);
setResults(null);
setShopLinks([]);
setInspo([]);

```
const bodyShape = getBodyShape();
const occasionText = occasions.length ? occasions.join(", ") : "everyday / general";
const measureText = inputMode === "measurements"
  ? `Measurements: Bust ${measurements.bust}", Waist ${measurements.waist}", Hips ${measurements.hips}"${measurements.height ? `, Height ${measurements.height}` : ""}.`
  : "";

const prompt = `You are an expert personal stylist. A woman with a ${bodyShape} body shape wants style advice. ${measureText} Occasions: ${occasionText}.
```

Respond ONLY with valid JSON (no markdown) in this exact structure:
{
“summary”: “Warm 1-2 sentence summary of her body type and overall styling approach”,
“styleRecommendations”: [
{ “title”: “Style name”, “description”: “2-3 sentences why it works for this body shape”, “tags”: [“tag1”,“tag2”,“tag3”] },
{ “title”: “…”, “description”: “…”, “tags”: […] }
],
“cuts”: [
{ “title”: “Cut name”, “description”: “Why this cut flatters this shape”, “tags”: […] },
{ “title”: “…”, “description”: “…”, “tags”: […] }
],
“fabrics”: [
{ “title”: “Fabric name”, “description”: “Why it works for her”, “tags”: […] },
{ “title”: “…”, “description”: “…”, “tags”: […] }
],
“avoid”: [“Item with brief reason”, “Item 2”, “Item 3”],
“shopSearchTerms”: [“specific clothing search term 1 for ${bodyShape} and ${occasionText}”, “term 2”],
“inspoSearchQuery”: “outfit inspiration ${bodyShape} body shape ${occasionText} women”
}`;

```
try {
  const res = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      model: "claude-sonnet-4-20250514",
      max_tokens: 1000,
      messages: [{ role: "user", content: prompt }],
    }),
  });
  const data = await res.json();
  const text = data.content?.map((c) => c.text || "").join("") || "";
  const parsed = JSON.parse(text.replace(/```json|```/g, "").trim());
  setResults({ ...parsed, bodyShape });

  const links = [];
  budgets.forEach((b) => {
    (RETAILERS[b] || []).forEach((r) => {
      const term = parsed.shopSearchTerms?.[0] || `${bodyShape} body shape outfit`;
      const searchUrl = `${r.url}/search?q=${encodeURIComponent(term)}`;
      links.push({ ...r, budget: b, searchUrl, id: `${b}-${r.name}`, badge: BUDGETS.find((x) => x.id === b)?.badge });
    });
  });
  setShopLinks(links);

  setSearchLoading(true);
  fetchInspo(parsed.inspoSearchQuery || `${bodyShape} body shape outfit ${occasionText}`, bodyShape);
} catch (e) {
  setError("Something went wrong. Please try again.");
} finally {
  setLoading(false);
}
```

};

const fetchInspo = async (query, bodyShape) => {
try {
const res = await fetch(“https://api.anthropic.com/v1/messages”, {
method: “POST”,
headers: { “Content-Type”: “application/json” },
body: JSON.stringify({
model: “claude-sonnet-4-20250514”,
max_tokens: 800,
tools: [{ type: “web_search_20250305”, name: “web_search” }],
messages: [{ role: “user”, content: `Search for outfit style inspiration for a woman with a ${bodyShape} body shape. Query: "${query}". Find 6 specific outfit ideas with descriptive titles, a short description of each look and the retailer/source where it can be found. Format as JSON array only, no other text: [{"title":"...","description":"...","source":"..."}]` }],
}),
});
const data = await res.json();
const text = data.content?.map((c) => c.text || “”).join(””) || “”;
const match = text.match(/[[\s\S]*?]/);
if (match) setInspo(JSON.parse(match[0]).slice(0, 6));
} catch (_) {}
finally { setSearchLoading(false); }
};

const bodyShape = getBodyShape();
const bodyShapeObj = BODY_SHAPES.find((s) => s.id === bodyShape);

return (
<>
<style>{STYLE}</style>
<div className="app">
<header className="header">
<div>
<p className="tagline">AI-powered personal styling</p>
<div className="logo">Fit<span>IQ</span></div>
</div>
<div className="nav-tabs">
<button className={`nav-tab ${view === "guide" ? "active" : ""}`} onClick={() => setView(“guide”)}>Style Guide</button>
<button className={`nav-tab ${view === "saved" ? "active" : ""}`} onClick={() => setView(“saved”)}>
Saved {saved.length > 0 && `(${saved.length})`}
</button>
<button className={`nav-tab ${view === "tips" ? "active" : ""}`} onClick={() => setView(“tips”)}>Shape Tips</button>
</div>
</header>

```
    {/* ── SHAPE TIPS VIEW ── */}
    {view === "tips" && (
      <div className="tips-section">
        <h2>Body Shape Style Tips</h2>
        <p>Select your body shape to explore curated styling guidance</p>
        <div className="tips-shape-select">
          {BODY_SHAPES.map((s) => (
            <button key={s.id} className={`tips-shape-btn ${tipsShape === s.id ? "active" : ""}`} onClick={() => setTipsShape(s.id)}>
              {s.icon} {s.label}
            </button>
          ))}
        </div>
        {tipsShape && SHAPE_TIPS[tipsShape] && (
          <>
            <div className="tip-box" style={{ marginBottom: 20 }}>
              <strong>About this shape</strong>
              {BODY_SHAPES.find((s) => s.id === tipsShape)?.tip}
            </div>
            <div className="tips-grid">
              <div className="tips-card">
                <h4>✓ Styles to Embrace</h4>
                <ul>{SHAPE_TIPS[tipsShape].embrace.map((t, i) => <li key={i}>{t}</li>)}</ul>
              </div>
              <div className="tips-card">
                <h4>✂ Best Cuts</h4>
                <ul>{SHAPE_TIPS[tipsShape].cuts.map((t, i) => <li key={i}>{t}</li>)}</ul>
              </div>
              <div className="tips-card">
                <h4>🧵 Recommended Fabrics</h4>
                <ul>{SHAPE_TIPS[tipsShape].fabrics.map((t, i) => <li key={i}>{t}</li>)}</ul>
              </div>
            </div>
            <div className="avoid-box" style={{ marginTop: 14 }}>
              <p className="rec-card-label">Things to Avoid</p>
              <div className="tag-list">
                {SHAPE_TIPS[tipsShape].avoid.map((a, i) => <span className="tag" key={i} style={{ color: "#999" }}>{a}</span>)}
              </div>
            </div>
          </>
        )}
      </div>
    )}

    {/* ── SAVED VIEW ── */}
    {view === "saved" && (
      <div className="saved-section">
        <h2>Saved Looks</h2>
        <p>Your bookmarked outfit ideas and shopping recommendations</p>
        {saved.length === 0 ? (
          <div className="empty-saved">
            <div style={{ fontSize: 40 }}>♡</div>
            <p>No saved looks yet. Tap ♡ on any item in your style guide to save it here.</p>
          </div>
        ) : (
          <div className="saved-grid">
            {saved.map((item) => (
              <div key={item.id} className="saved-card">
                <div className="saved-card-top">
                  <div>
                    <p style={{ fontSize: 10, letterSpacing: "0.1em", textTransform: "uppercase", color: "#8b7355", marginBottom: 5 }}>{item.type}</p>
                    <h4 style={{ fontSize: 14, fontWeight: 500 }}>{item.title}</h4>
                  </div>
                  <button className="remove-btn" onClick={() => saveItem(item)}>×</button>
                </div>
                <p style={{ fontSize: 12, color: "#888", lineHeight: 1.6 }}>{item.description}</p>
                {item.url && (
                  <a href={item.url} target="_blank" rel="noopener noreferrer" style={{ fontSize: 12, color: "#8b7355", textDecoration: "none" }}>
                    Shop at {item.title} →
                  </a>
                )}
                {item.price && <span style={{ fontSize: 11, color: "#aaa" }}>{item.price}</span>}
              </div>
            ))}
          </div>
        )}
      </div>
    )}

    {/* ── GUIDE VIEW ── */}
    {view === "guide" && (
      <div className="main">
        <aside className="sidebar">
          <p className="section-title">Body Profile</p>
          <div className="tab-group">
            <button className={`tab ${inputMode === "measurements" ? "active" : ""}`} onClick={() => setInputMode("measurements")}>Measurements</button>
            <button className={`tab ${inputMode === "shape" ? "active" : ""}`} onClick={() => setInputMode("shape")}>Body Shape</button>
          </div>

          {inputMode === "measurements" && (
            <div>
              {[["bust","Bust (inches)"],["waist","Waist (inches)"],["hips","Hips (inches)"],["height","Height (optional)"]].map(([k,l]) => (
                <div className="form-group" key={k}>
                  <label>{l}</label>
                  <input type="number" placeholder={k === "height" ? `e.g. 5'6"` : "e.g. 36"}
                    value={measurements[k]}
                    onChange={(e) => setMeasurements((m) => ({ ...m, [k]: e.target.value }))} />
                </div>
              ))}
              {bodyShapeObj && (
                <div className="tip-box">
                  <strong>Detected: {bodyShapeObj.label}</strong>
                  {bodyShapeObj.tip}
                </div>
              )}
            </div>
          )}

          {inputMode === "shape" && (
            <div>
              <div className="shape-grid">
                {BODY_SHAPES.map((s) => (
                  <button key={s.id} className={`shape-btn ${selectedShape === s.id ? "active" : ""}`} onClick={() => setSelectedShape(s.id)}>
                    <span className="shape-icon">{s.icon}</span>{s.label}
                  </button>
                ))}
              </div>
              {selectedShape && (
                <div className="tip-box">
                  <strong>{BODY_SHAPES.find((s) => s.id === selectedShape)?.label}</strong>
                  {BODY_SHAPES.find((s) => s.id === selectedShape)?.tip}
                </div>
              )}
            </div>
          )}

          <div style={{ marginTop: 26 }}>
            <p className="section-title">Occasions</p>
            <div className="occasion-group">
              {OCCASIONS.map((o) => (
                <button key={o} className={`occasion-btn ${occasions.includes(o) ? "active" : ""}`} onClick={() => toggleOccasion(o)}>{o}</button>
              ))}
            </div>
          </div>

          <div>
            <p className="section-title">Budget Range</p>
            <div className="budget-row">
              {BUDGETS.map((b) => (
                <button key={b.id} className={`budget-btn ${budgets.includes(b.id) ? "active" : ""}`} onClick={() => toggleBudget(b.id)}>
                  <div style={{ fontWeight: 600, marginBottom: 2 }}>{b.symbol}</div>
                  <div>{b.label}</div>
                </button>
              ))}
            </div>
          </div>

          <button className="cta-btn" disabled={!canSubmit() || loading} onClick={fetchAll}>
            {loading ? "Styling…" : "Get My Style Guide"}
          </button>
        </aside>

        <main className="content">
          {!results && !loading && (
            <div className="empty-state">
              <div className="empty-icon">✦</div>
              <p>Enter your measurements or select your body shape to get a personalized style guide with shopping recommendations.</p>
            </div>
          )}

          {loading && (
            <div className="empty-state">
              <div className="loading"><div className="spinner" />Building your personal style guide…</div>
            </div>
          )}

          {error && <div className="error">{error}</div>}

          {results && (
            <div>
              <div className="results-header">
                <h2>Your Style Guide{bodyShapeObj ? ` — ${bodyShapeObj.label}` : ""}</h2>
                <p>{results.summary}</p>
              </div>

              <p className="section-title">Recommended Styles</p>
              <div className="recs-grid">
                {results.styleRecommendations?.map((s, i) => (
                  <div className="rec-card" key={i}>
                    <button className={`fav-btn ${isSaved(`style-${i}`) ? "saved" : ""}`}
                      onClick={() => saveItem({ id: `style-${i}`, type: "Style", title: s.title, description: s.description })}>
                      {isSaved(`style-${i}`) ? "♥" : "♡"}
                    </button>
                    <p className="rec-card-label">Style</p>
                    <h3>{s.title}</h3>
                    <p>{s.description}</p>
                    <div className="tag-list">{s.tags?.map((t) => <span className="tag" key={t}>{t}</span>)}</div>
                  </div>
                ))}
              </div>

              <div className="two-col">
                <div>
                  <p className="section-title">Best Cuts</p>
                  {results.cuts?.map((c, i) => (
                    <div className="rec-card" key={i}>
                      <button className={`fav-btn ${isSaved(`cut-${i}`) ? "saved" : ""}`}
                        onClick={() => saveItem({ id: `cut-${i}`, type: "Cut", title: c.title, description: c.description })}>
                        {isSaved(`cut-${i}`) ? "♥" : "♡"}
                      </button>
                      <p className="rec-card-label">Cut</p>
                      <h3>{c.title}</h3>
                      <p>{c.description}</p>
                      <div className="tag-list">{c.tags?.map((t) => <span className="tag" key={t}>{t}</span>)}</div>
                    </div>
                  ))}
                </div>
                <div>
                  <p className="section-title">Fabrics to Embrace</p>
                  {results.fabrics?.map((f, i) => (
                    <div className="rec-card" key={i}>
                      <button className={`fav-btn ${isSaved(`fab-${i}`) ? "saved" : ""}`}
                        onClick={() => saveItem({ id: `fab-${i}`, type: "Fabric", title: f.title, description: f.description })}>
                        {isSaved(`fab-${i}`) ? "♥" : "♡"}
                      </button>
                      <p className="rec-card-label">Fabric</p>
                      <h3>{f.title}</h3>
                      <p>{f.description}</p>
                      <div className="tag-list">{f.tags?.map((t) => <span className="tag" key={t}>{t}</span>)}</div>
                    </div>
                  ))}
                </div>
              </div>

              {results.avoid?.length > 0 && (
                <div className="avoid-box">
                  <p className="rec-card-label">Things to Avoid</p>
                  <div className="tag-list">
                    {results.avoid.map((a, i) => <span className="tag" key={i} style={{ color: "#999" }}>{a}</span>)}
                  </div>
                </div>
              )}

              <div className="divider" />

              {shopLinks.length > 0 && (
                <div>
                  <h3 className="section-heading">Shop the Look</h3>
                  <p className="section-sub">Curated retailers across all budgets — click any to search for styles tailored to your shape</p>
                  <div className="shop-grid">
                    {shopLinks.map((shop) => (
                      <a key={shop.id} href={shop.searchUrl} target="_blank" rel="noopener noreferrer" className="shop-card">
                        <button className={`fav-btn ${isSaved(`shop-${shop.id}`) ? "saved" : ""}`}
                          onClick={(e) => { e.preventDefault(); saveItem({ id: `shop-${shop.id}`, type: "Retailer", title: shop.name, description: shop.desc, url: shop.url, price: shop.price }); }}>
                          {isSaved(`shop-${shop.id}`) ? "♥" : "♡"}
                        </button>
                        <span className={`retailer-badge ${shop.badge}`}>{BUDGETS.find((b) => b.id === shop.budget)?.symbol}</span>
                        <h4>{shop.name}</h4>
                        <p>{shop.desc}</p>
                        <div className="shop-card-footer">
                          <span className="price-range">{shop.price}</span>
                          <span style={{ color: "#ccc" }}>→</span>
                        </div>
                      </a>
                    ))}
                  </div>
                </div>
              )}

              <div className="divider" />

              <div>
                <h3 className="section-heading">Outfit Inspiration</h3>
                <p className="section-sub">Real outfit ideas sourced from across the web for your body type and occasions</p>
                {searchLoading && <div className="loading"><div className="spinner" />Searching for outfit inspiration…</div>}
                {inspo.length > 0 && (
                  <div className="inspo-grid">
                    {inspo.map((item, i) => (
                      <div key={i} className="inspo-card">
                        <button className={`fav-btn ${isSaved(`inspo-${i}`) ? "saved" : ""}`}
                          onClick={() => saveItem({ id: `inspo-${i}`, type: "Inspiration", title: item.title, description: item.description })}>
                          {isSaved(`inspo-${i}`) ? "♥" : "♡"}
                        </button>
                        <div className="inspo-icon">✦</div>
                        <h4>{item.title}</h4>
                        <p>{item.description}</p>
                        {item.source && <span className="inspo-source">via {item.source}</span>}
                      </div>
                    ))}
                  </div>
                )}
              </div>
            </div>
          )}
        </main>
      </div>
    )}
  </div>
</>
```

);
}