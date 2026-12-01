# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: landing.spec.ts >> Brain Vault Landing Page by Parth Pancholi >> Landing page renders flawlessly with continuous animations and navigates to app
- Location: tests/landing.spec.ts:4:3

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: locator('h1')
Expected substring: "AMOLED Neural Knowledge Graph"
Received string:    "Meet your vault,your AI second brain."
Timeout: 5000ms

Call log:
  - Expect "toContainText" locator('h1') with timeout 5000ms
  - waiting for locator('h1')
    14 × locator resolved to <h1 class="atlas-display atlas-h1 mt-6 sm:mt-10">…</h1>
       - unexpected value "Meet your vault,your AI second brain."

```

```yaml
- heading "Meet your vault, your AI second brain." [level=1]
```

# Test source

```ts
  1  | import { test, expect } from '@playwright/test';
  2  | 
  3  | test.describe('Brain Vault Landing Page by Parth Pancholi', () => {
  4  |   test('Landing page renders flawlessly with continuous animations and navigates to app', async ({ page }) => {
  5  |     const consoleErrors: string[] = [];
  6  |     page.on('console', (msg) => {
  7  |       if (msg.type() === 'error') {
  8  |         consoleErrors.push(msg.text());
  9  |       }
  10 |     });
  11 | 
  12 |     // 1. Visit landing page
  13 |     await page.goto('/');
  14 | 
  15 |     // 2. Check title and main headlines
  16 |     await expect(page).toHaveTitle(/Brain Vault|Tessera/i);
> 17 |     await expect(page.locator('h1')).toContainText('AMOLED Neural Knowledge Graph');
     |                                      ^ Error: expect(locator).toContainText(expected) failed
  18 |     await expect(page.locator('text=Parth Pancholi').first()).toBeVisible();
  19 | 
  20 |     // 3. Verify Canvas Graph View is present and running
  21 |     const canvas = page.locator('canvas').first();
  22 |     await expect(canvas).toBeVisible();
  23 | 
  24 |     // 4. Verify Live AI Streamer is streaming
  25 |     await expect(page.locator('text=Universal AI Dynamic Expander')).toBeVisible();
  26 | 
  27 |     // 5. Verify Continuous Marquee
  28 |     await expect(page.locator('text=Claude 3.7 Sonnet').first()).toBeVisible();
  29 |     await expect(page.locator('text=Created by Parth Pancholi').first()).toBeVisible();
  30 | 
  31 |     // 6. Verify Interactive Feature Tabs
  32 |     await expect(page.locator('text=60 FPS Graph Physics').first()).toBeVisible();
  33 |     await page.click('text=AMOLED Pure Black');
  34 |     await expect(page.locator('text=Designed for OLED displays. Zero backlight bleed.')).toBeVisible();
  35 | 
  36 |     // 7. Verify Architecture Pipeline
  37 |     await expect(page.locator('text=From raw thought to a living neural universe.')).toBeVisible();
  38 | 
  39 |     // 8. Verify Bento Grid
  40 |     await expect(page.locator('text=Engineered for pure cognitive flow.')).toBeVisible();
  41 |     await expect(page.locator('text=OLED Pixel Shutoff. Neon Synaptic Brilliance.')).toBeVisible();
  42 | 
  43 |     // 9. Verify Creator Showcase
  44 |     await expect(page.locator('text=Crafted with love by Parth Pancholi')).toBeVisible();
  45 | 
  46 |     // Take full page screenshot
  47 |     await page.screenshot({ path: 'landing-desktop.png', fullPage: true });
  48 | 
  49 |     // 10. Test Launching Demo via Magnetic Button
  50 |     const demoButton = page.locator('button:has-text("Launch Interactive Demo")').first();
  51 |     await demoButton.click();
  52 | 
  53 |     // Ensure we navigated to /demo (WorkspacePage)
  54 |     await expect(page).toHaveURL(/\/demo/);
  55 |     await expect(page.locator('text=brain-vault-engine.canvas2d').or(page.locator('header'))).toBeVisible();
  56 | 
  57 |     // Test going back to website
  58 |     const websiteLink = page.locator('a:has-text("Website")');
  59 |     if (await websiteLink.isVisible()) {
  60 |       await websiteLink.click();
  61 |       await expect(page).toHaveURL('/');
  62 |     }
  63 | 
  64 |     // Assert no fatal JS console errors occurred
  65 |     expect(consoleErrors).toHaveLength(0);
  66 |   });
  67 | });
  68 | 
```