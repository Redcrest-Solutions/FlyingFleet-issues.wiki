Flying Fleet uses SVG in different areas for example as bill footer or as template for the vouchers. [Affinity Designer](https://www.affinity.studio/) (free) is a good solution to produce such SVG.

However SVG has a few issues:
- Fonts are not stored within the SVG, therefore if you use other fonts than the standard Arial, and it doesn't need to be replaced by a place holder, you may convert your texts as curves.
- It is important that your text is exported without too much tspan tags, otherwise the layout may move when rendering (check out our used defaults here after).
- Text ligatures may not work well, select all your text layers, then use the menu "Text" => "Ligatures" => "Use None"

You may then export your document as SVG with the following settings (based on the preset "SVG (for export)"):
<img width="418" height="798" alt="image" src="https://github.com/user-attachments/assets/1055bfdf-0193-49d7-9a62-640616d5a2c8" />

Make sure the "Longer text spans" is selected. If you want to keep your fonts as is and no place holders are used, you may also check the "Export text as curves".

<!-- {"keywords": ["svg"], "category": "technical" } -->