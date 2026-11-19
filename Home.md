## AI Provider DeepL

Translate text and HTML in Backdrop with DeepL. Choose the default style or request more formal or more informal wording for supported languages.

## Set up Backdrop

1. Install and enable this module with AI and Key. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. Create a DeepL API key and store it as an Authentication key in Backdrop. [DeepL API keys](https://www.deepl.com/your-account/keys) Manage Backdrop keys at `admin/config/system/keys`.
3. Open **Configuration → AI → Settings → Providers** (`admin/config/ai/settings`). Select the DeepL key and set **API Account Tier** and **Default Formality**. Save the settings.

## Use and troubleshoot

In a translation feature, choose DeepL and test a short sentence with an explicit target language. The adapter offers `deepl-default`, `deepl-formal`, and `deepl-informal`. The last two request `prefer_more` and `prefer_less` formality. DeepL preserves HTML tags by default.

**API Account Tier** can auto-detect, force Free, or force Pro. Auto-detect sends keys ending in `:fx` to `api-free.deepl.com` and other keys to `api.deepl.com`. For authentication failures, first check the key and tier. A `custom_endpoint` in `ai_provider_deepl.settings` overrides the tier endpoint. Set it through configuration management when using a proxy.

The adapter translates the last user message for chat and the prompt for completions. Supply the target language through `context_extra['target_langcode']` or `target_lang`. Otherwise, the adapter looks for “into/to {language}” in the system prompt and matches it to a site language. An unresolved system prompt causes an exception. With neither a target nor a system prompt, the adapter defaults to English. Pass `source_langcode` to specify the source language.

Developers can call the adapter's `translate()` method with a string or an array of strings and pass `formality`, `tag_handling`, and `preserve_formatting`. `deepl-default` and direct calls without a formality option use **Default Formality**. Tool calls return no tools. Vision, embeddings, image generation, speech, and moderation are unavailable.
