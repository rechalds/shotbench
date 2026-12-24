# Shotbench

Compare image-editing models on one real customer job: turning a product photo into a studio shot.

## Why
- **User problem:** a seller wants a clean product photo without the product itself changing.
- **Metric:** cost per usable image (quality 4+ and product unchanged).
- **Design:** one static HTML file, no backend. Cheap to host and easy to explain.
- **Blind rating:** model names are hidden so brand preference doesn't affect scores.

## Use it
1. Open the page and add a product photo.
2. Either paste a fal API key and run all models, or upload outputs you made elsewhere.
3. Start blind rating, score each shot, and read the verdict.

## Limits
- A few shots from one rater is not a reliable benchmark.
- Prices are editable estimates, not billing data. Failed calls are assumed to cost nothing.
- A key typed into a browser is visible to that browser. A production version needs a server proxy.
- Images are not kept after a reload; scores are.

## At scale, I would add
A server proxy, a job queue with retries, stored test sets, several raters and per-model failure alerts.
