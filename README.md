# Digital Coupon Clippers

Automated JavaScript bookmarklets for clipping digital coupons from CVS, Publix, and Walgreens. **Does not work on mobile browsers.**

### 🔗 Copy & Paste Bookmarklet Code

**CVS Clipper**: 
```javascript
javascript:(async()=>{const delay=ms=>new Promise(r=>setTimeout(r,ms)),scrollDelay=1000,clipDelay=500;let clipped=0,scrollCount=0;const isAtBottom=()=>(window.innerHeight+window.scrollY)>=document.body.offsetHeight-100;console.log("📜 CVS Clipper started...");while(!isAtBottom()&&scrollCount<50){let coupons=[...document.querySelectorAll("button.coupon-action.button-blue.sc-send-to-card-action")];for(let btn of coupons){if(btn.offsetParent!==null&&!btn.disabled){try{btn.scrollIntoView({behavior:"smooth",block:"center"});const rect=btn.getBoundingClientRect();const x=rect.left+rect.width/2+(Math.random()-0.5)*10;const y=rect.top+rect.height/2+(Math.random()-0.5)*10;btn.dispatchEvent(new MouseEvent('mousedown',{bubbles:true,clientX:x,clientY:y}));btn.dispatchEvent(new MouseEvent('mouseup',{bubbles:true,clientX:x,clientY:y}));btn.click();clipped++;console.log(`🔘 Clipped #${clipped}`);await delay(clipDelay);}catch(e){console.warn("⚠️ Clip failed:",e);}}}scrollCount++;window.scrollBy(0,500);await delay(scrollDelay);console.log(`📍 Scroll ${scrollCount}, at bottom: ${isAtBottom()}`);}console.log(`🎉 Done! Clipped ${clipped} coupons.`);alert(`🎉 Done!\nYou clipped ${clipped} new coupon${clipped===1?"":"s"}.`);})();
```

**Publix Clipper**: 
```javascript
javascript:(async()=>{console.log("🟢 Publix Clipper started");const delay=t=>new Promise(r=>setTimeout(r,t));const randomDelay=(min,max)=>delay(Math.floor(Math.random()*(max-min+1))+min);let clipped=0;const scrollToEl=e=>e.scrollIntoView({behavior:"smooth",block:"center"});const humanClick=async(btn)=>{const rect=btn.getBoundingClientRect();const x=rect.left+rect.width*0.5+Math.random()*10-5;const y=rect.top+rect.height*0.5+Math.random()*10-5;btn.focus();btn.dispatchEvent(new MouseEvent("mouseover",{bubbles:true,clientX:x,clientY:y}));await delay(50);btn.dispatchEvent(new MouseEvent("mousedown",{bubbles:true,clientX:x,clientY:y}));await delay(50);btn.dispatchEvent(new MouseEvent("mouseup",{bubbles:true,clientX:x,clientY:y}));btn.click();};async function clickLoadMoreAndWait(){const btn=document.querySelector('button[data-qa-automation="button-Load more"]');if(!btn)return false;console.log("⬇️ Load more found, clicking...");scrollToEl(btn);await humanClick(btn);window.scrollTo(0,document.body.scrollHeight);let retries=10,last=0;while(retries-->0){await delay(1000);let current=Array.from(document.querySelectorAll('button.p-coupon-button')).filter(e=>e.textContent?.trim()==="Clip coupon").length;if(current>last){console.log(`✅ Found ${current} coupons after load.`);return true;}}console.log("❌ No new coupons after Load more.");return false;}let pass=0,maxPasses=25;for(;pass++<maxPasses;){let buttons=Array.from(document.querySelectorAll('button.p-coupon-button')).filter(e=>e.textContent?.trim()==="Clip coupon");console.log(`🔍 Pass ${pass}: ${buttons.length} unclipped coupons`);if(buttons.length===0){const loaded=await clickLoadMoreAndWait();if(!loaded)break;}else{for(const btn of buttons){scrollToEl(btn);try{await humanClick(btn);clipped++;console.log(`🧾 Clipped #${clipped}`);await randomDelay(250,400);}catch(e){console.warn("❌ Failed to click:",e);}}}}console.log(`✅ Publix Clipper finished. Total clipped: ${clipped}`);alert(`✅ Publix Clipper finished. Total clipped: ${clipped}`);})();
```

**Walgreens Clipper**

Sign in on the [Walgreens coupons page](https://www.walgreens.com/offers/offers.jsp). The bookmarklet scrolls each available coupon into view and counts it when its card displays **Clipped**. It scrolls down to load the next batch and finishes after 10 seconds without new coupons or scrolling progress.

```javascript
javascript:void (async () => { if (!["www.walgreens.com", "walgreens.com"].includes(location.hostname)) { alert("Open the Walgreens coupon page and sign in first."); return; } if (document.walgreensClipperRunning) return; document.walgreensClipperRunning = true; const delay = ms => new Promise(resolve => setTimeout(resolve, ms)); const buttons = root => [...root.querySelectorAll("button[aria-label]")].filter(button => button.getAttribute("aria-label").trim() === "Clip coupon"); const hasConfirmation = card => [...card.querySelectorAll("strong")].some(label => label.innerText.trim() === "Clipped"); const availableCoupon = () => buttons(document).find(item => item.getClientRects().length && !item.disabled && item.getAttribute("aria-disabled") !== "true"); async function nextCoupon() { let button = availableCoupon(); if (button) return button; const page = document.scrollingElement; const step = Math.max(1, Math.floor(page.clientHeight * 0.8)); if (page.scrollTop > 0 && page.scrollTop + page.clientHeight >= page.scrollHeight - 1) { window.scrollBy({top: -step, behavior: "instant"}); await delay(250); } let quietPolls = 0; while (!button && quietPolls < 20) { const previousTop = page.scrollTop; const previousHeight = page.scrollHeight; window.scrollBy({top: step, behavior: "instant"}); await delay(500); quietPolls = page.scrollTop > previousTop || page.scrollHeight !== previousHeight ? 0 : quietPolls + 1; button = availableCoupon(); } return button; } let confirmed = 0; let status = "No more available coupons appeared after scrolling."; try { while (true) { const button = await nextCoupon(); if (!button) break; const summaryId = (button.getAttribute("aria-describedby") || "").split(/\s+/).find(id => id.startsWith("summary")); const summary = summaryId && document.getElementById(summaryId); let card = button.parentElement; while (summary && !card.contains(summary)) card = card.parentElement; if (card === document.body || card === document.documentElement || buttons(card).length !== 1 || hasConfirmation(card)) { status = "Stopped because the coupon card could not be identified."; break; } button.scrollIntoView({block: "center", behavior: "instant"}); button.click(); let attempts = 0; while (attempts++ < 40 && !(card.isConnected && hasConfirmation(card))) await delay(250); if (!card.isConnected || !hasConfirmation(card)) { status = "Stopped while waiting for Walgreens to confirm the last clip. Check that coupon before running again."; break; } confirmed++; console.log("Walgreens confirmed clip", confirmed); await delay(500); } } catch (error) { status = "Stopped after a page error. See the browser console."; console.error("Walgreens Clipper", error); } finally { delete document.walgreensClipperRunning; alert(`Walgreens confirmed ${confirmed} new coupon(s).\n${status}`); } })();
```

### Installation Instructions:
1. **Copy** the entire code block above (or appropriate .txt file)
2. **Right-click your bookmarks bar** → "Add page" or "Add bookmark"
3. **Name**: Enter "CVS Clipper", "Publix Clipper", or "Walgreens Clipper"
4. **URL**: Paste the copied JavaScript code (starting with `javascript:`)
5. **Save the bookmark**

## How to Use

1. Navigate to the store's digital coupon page and sign in
2. Click your bookmarklet in the bookmarks bar
3. Watch the automation run (check browser console for progress)
4. Wait for completion alert showing total coupons clipped

## Legal Disclaimer

These bookmarklets are provided for educational and personal use only. Users are responsible for:

- Ensuring compliance with store Terms of Service
- Respecting website usage policies  
- Using automation responsibly and ethically

**Use at your own discretion and risk.**

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.