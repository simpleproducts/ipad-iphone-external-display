# Which iPads and iPhones extend to an external display, and which only mirror

One CSV: every iPad released since 2018 and every iPhone with USB-C, one row per model line (<!-- rows -->33<!-- /rows --> rows), with what
each one does with a monitor or TV. Checked against Apple's own pages on **<!-- checked -->29 November 2026<!-- /checked -->** (iPadOS 27, iOS 27).

- **The table, readable:** https://screencommand.app/ipad-iphone-external-display
  (also in [Japanese](https://screencommand.app/ja/ipad-iphone-external-display),
  [Traditional Chinese](https://screencommand.app/zh-Hant/ipad-iphone-external-display) and
  [Korean](https://screencommand.app/ko/ipad-iphone-external-display))
- **The file:** [`ipad-iphone-external-display.csv`](ipad-iphone-external-display.csv) (UTF-8, comma-separated, one
  header row), the same file as https://screencommand.app/ipad-iphone-external-display.csv. A workflow copies it from
  there once a month when it has changed.
- **Also on:** [Hugging Face](https://huggingface.co/datasets/SimpleProductsStudio/ipad-iphone-external-display),
  [Kaggle](https://www.kaggle.com/datasets/simpleproductsllc/ipad-and-iphone-external-display-support) and
  [Zenodo](https://doi.org/10.5281/zenodo.25437180) (DOI 10.5281/zenodo.25437180, for citing), copies uploaded on
  20 December 2026. The site and this repository have the latest rows.

## Columns

| Column | What it holds |
|---|---|
| `model` | Apple's model name. Two sizes with the same chip and output share a row. |
| `family` | iPad, iPad mini, iPad Air, iPad Pro or iPhone |
| `year` | Year introduced |
| `chip` | Apple's chip name |
| `port` | USB-C, Thunderbolt / USB 4, or Lightning |
| `usb_speed` | USB speed as Apple's Tech Specs state it, or "not stated by Apple" |
| `best_wired_output` | The highest resolution and refresh Apple states for an external display (over USB-C, or through Apple's Lightning Digital AV Adapter on Lightning iPads); "none" where the port carries no video |
| `hdmi_2_0_adapter_output` | What a USB-C to HDMI 2.0 adapter gets, from Apple's USB-C display articles |
| `extended_display` | `yes` if the model is on Apple's iPadOS 27 list of iPads that support extended displays; otherwise `no` (it mirrors) |
| `stage_manager_on_external_display` | `yes` for the models on both of Apple's iPadOS 27 lists, models that support Stage Manager and models that support extended displays. The iPad mini (A20 Pro) is on the extended-display list only: it extends without Stage Manager. iPhone has no Stage Manager |
| `with_a_display` | `extends or mirrors`, or `mirrors only` |
| `newest_os` | The newest iPadOS or iOS the model runs |
| `model_numbers` | Apple's A-numbers, space-separated |
| `apple_tech_specs` | Apple's Tech Specs page(s) for the row, space-separated |
| `checked` | The day every row was last checked |

## Sources

Every value comes from Apple: each model's Tech Specs page (linked in its row), Apple's pages that identify
[iPad](https://support.apple.com/en-us/108043) and [iPhone](https://support.apple.com/en-us/108044) models, the
iPadOS 27 lists of [models that support extended displays](https://support.apple.com/guide/ipad/aside/ipad3de50547/27.0/ipados/27.0)
and [models that support Stage Manager](https://support.apple.com/guide/ipad/aside/ipad7a0645dd/27.0/ipados/27.0),
and Apple's USB-C display articles for [iPad](https://support.apple.com/en-us/108894) and
[iPhone](https://support.apple.com/en-us/105099). No rumours, no leaks, no unreleased models.

The rows are checked again whenever Apple ships an iPad, an iPhone, iPadOS or iOS. Found a wrong cell? Open an issue
with the Apple page that shows it.

## Licence

[CC BY 4.0](LICENSE). Use it anywhere, including in articles, wikis, apps and AI answers, as long as you credit
"ScreenCommand (screencommand.app)" and link https://screencommand.app/ipad-iphone-external-display.

## Changelog

- **2026-12-20:** Copies on Hugging Face, Kaggle and Zenodo (linked above; Zenodo gives the DOI).
- **2026-12-11:** The CSV now follows the site: a workflow copies it from screencommand.app once a month when it has
  changed (the commit history lists each change).
- **2026-11-29:** Stage Manager on a display: the iPad mini (A20 Pro) is now `no`. It extends, on Apple's iPadOS 27
  list of models that support extended displays, but Apple's list of models that support Stage Manager doesn't include
  it. Every other row checked again, unchanged.
- **2026-11-26:** Added the iPad mini (A20 Pro), 2026: it extends, at up to 4K 60Hz, the first iPad without an M-series
  chip on Apple's extended-display list. Added the iPad Pro (M5)'s 5K 120Hz mode. Every other row checked again,
  unchanged. First publication.
- **2026-10-25:** Every row checked against Apple's Tech Specs, identify-your-model pages, the iPadOS 27
  extended-display list and the USB-C display articles.

Maintained by [Simple Products](https://simpleproducts.studio), the makers of ScreenCommand.
