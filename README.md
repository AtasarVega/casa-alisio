# Casa Alisio guest guide

A small demo site: the help page of a made-up holiday apartment in Gran Canaria, with an AI chat and a search bar that answer guests' questions about the stay. The chat is [AI Connect](https://github.com/tensorpass/aiconnect), the open-source SDK by TensorPass. Each visitor's questions run on their own AI account (the AI Wallet extension, the TensorPass app, or an OpenRouter sign-in), so the site has no API key and no server.

Casa Alisio does not exist. The address details, host contact and house facts are invented.

## How it's built

Plain static files with no build step. `index.html` is the guest guide and `notes.html` is a short write-up of what I ran into during setup. `styles.css` holds the design. One script tag loads the AI Connect Web Components (`@tensorpass/aiconnect-elements@0.1.21`) from jsDelivr, and the page uses two of its elements: `<aiconnect-chat variant="popup">` for the floating chat and `<aiconnect-search>` for the search bar. `guide.js` holds the house facts and sets them as the `system` attribute on both elements, so the model answers only from those facts and tells the guest to contact the host when it doesn't know. The files work on GitHub Pages as they are.

## Run it locally

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765/. To ask a question you need to connect an AI account when the chat asks for it.

## Credits

- Chat and search: [AI Connect](https://github.com/tensorpass/aiconnect) by TensorPass, Apache-2.0. This demo is not an official TensorPass project.
- Built by Atasar Vega.

## License

The demo's own files are under the MIT License. See [LICENSE](LICENSE).
