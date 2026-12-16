# NOVA

NOVA is a small Arabic-first AI assistant with chat, writing, translation, and
summarization modes. Its web app is configured for GitHub Pages and can be
opened in a mobile browser such as Kiwi after Pages is enabled for the repository.

On first open, enter your Gemini API key from
[Google AI Studio](https://aistudio.google.com/apikey). The key is held only in
page memory and is cleared when the page is closed or refreshed. It is sent
directly to Google's Gemini API; it is not stored in this repository or sent
to a project backend.

GitHub Pages deploys the static web app from `site/` on pushes to `main`.

## Android app

The original Android project is still available in `app/`.
