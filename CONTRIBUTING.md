# Contributing

Thank you for helping improve this site. Please read these steps before you start.

## Ground rules

- Keep the content faithful to the source texts. Cite the book and page when you add or change a quotation or claim.
- Keep the site a single static page with no build step, unless the maintainers agree otherwise.
- Do not commit secrets, credentials, or personal data.
- Only add images you have the right to share. Give family photos to the maintainers privately if they are not yet public.

## Steps

1. **Fork the repository** on GitHub using the **Fork** button.
2. **Clone your fork:**
   ```bash
   git clone https://github.com/<your-username>/borodadu.git
   cd borodadu
   ```
3. **Create a branch** for your change:
   ```bash
   git checkout -b short-description-of-change
   ```
4. **Make your change.** Keep it focused on one topic. Do not reformat unrelated code.
5. **Check it locally:**
   ```bash
   python -m http.server 8000
   ```
   Open http://localhost:8000 and check the sections you changed, on both a wide and a narrow window.
6. **Commit with a clear message:**
   ```bash
   git add -A
   git commit -m "Fix caption under the family photo"
   ```
7. **Push your branch to your fork:**
   ```bash
   git push -u origin short-description-of-change
   ```
8. **Open a pull request** against `bubulg1/borodadu` `main`. In the description, explain what changed and why, and include a screenshot for visual changes.
9. **Respond to review.** Push more commits to the same branch to update the pull request.

Pull requests are reviewed and merged by the maintainer. Changes to `main` are not pushed directly.
