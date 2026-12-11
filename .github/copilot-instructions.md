# Copilot instructions for Microsoft Learn

These instructions define a unified style and process standard for authoring and maintaining learn.microsoft.com documentation with GitHub Copilot or other AI assistance.

## Learn-wide instructions

The following instructions apply to all Microsoft Learn documentation authored with AI assistance. The Learn product team updates this guidance periodically as needed. Each repository shouldn't update this guidance to avoid being overwritten, but update the repository-specific instructions as needed.

### AI usage and disclosure
All Markdown content created or substantially modified with AI assistance must include an `ai-usage` front matter entry:
- `ai-usage: ai-generated` – AI produced the initial draft with minimal human authorship.
- `ai-usage: ai-assisted` – Human-directed, reviewed, and edited with AI support.
- Omit only for content that was written entirely by humans and has never been created or substantially modified with AI assistance.

Avoid adding or updating the `ai-usage` tag if the changes proposed are confined solely to:
- Links (link text and URLs).
- Single words or phrases of up to 3 words, such as entries in table cells.
- Less than 5% of the article's word count.

### Writing style

Follow the [Microsoft Writing Style Guide](https://learn.microsoft.com/style-guide/welcome/) with these specifics:

#### Voice and tone

- Use an active voice, second person addressing reader directly.
- Use a conversational tone with contractions.
- Use the present tense for instructions and descriptions.
- Use the imperative mood for instructions ("Call the method" not "You should call the method").
- Use "might" instead of "may" for possibility.
- Avoid "we" and "our" when referring to documentation authors. Instead, say "Microsoft."

#### Structure and format

- Sentence case headings. Don't start any heading with a gerund, including the H1 title.
- Be concise, and break up long sentences.
- Use the Oxford comma in lists.
- Number all ordered list items as "1." (not sequential numbering like "1.", "2.", "3.", etc.)
- Complete sentences with proper punctuation in all list items.
- Avoid "etc." or "and so on" – provide complete lists or use "for example."
- No consecutive headings without content between them. Introductory text should be included to provide context for the following section.
- There is always Heading 1 (H1) at the top of the article. H1 is only used once at the top of the article. Subsequent sections should use H2, H3, and H4 headings in a hierarchical manner. Only use H2, H3, and H4 headings if there are to be at least two sections under the previous heading.

#### Formatting conventions

- Use **Bold** for UI elements.
- Use `Code style` for file names, folders, and custom types.
- Use `:::no-loc text="<string>":::` for non-localizable text so it's not translated.
- Use raw URLs in angle brackets.
- Use relative links for files in this repo.
- Remove `https://learn.microsoft.com/en-us` from learn.microsoft.com links.

## Repository-specific instructions

The following instructions are specific to this repository. Repository maintainers might update these instructions as needed.

### Preview content

If prompted to add (preview) tags to content, ensure that the label appears in the metadata title and after the H1 title. It always appears as (preview) with a lowercase "p" in parentheses. The (preview) label is also added after the title in the TOC. If an article has the (preview) label, it should also have [!INCLUDE [cc-preview-features-top-note](../includes/cc-preview-features-top-note.md)] placed directly at the top of the article under H1. If no other IMPORTANT notes exist already, add this include file after the opening paragraph:[!INCLUDE [cc-preview-features-standard-important-note](../includes/cc-preview-features-standard-important-note.md)].

Sometimes there is a preview feature or product that has content within an existing article that is not labeled as (preview).
In this case the (preview) label applies only to the relevant content section header (for example, `## Feature name (preview)`), not the entire article.
Ask if any includes should be added to the section.

### Product names and terminology

Follow the guidance in https://learn.microsoft.com/en-us/product-style-guide-msft-internal/welcome/

Some names are not listed in the product style guide yet. The names should always match how they appear in the product itself and be used consistently throughout the documentation. Power Platform naming conventions typically use descriptive names written in sentence case. Occasionally, there are branded names that should be used as they appear in the product, even if they deviate from sentence case. One such example is "Copilot Credits."

### Metadata

For information about metadata, refer to https://learn.microsoft.com/en-us/help/platform/metadata-all-attributes
