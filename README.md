# Siyuan Iconify Emoji Plugin

<p align="center"><img src="icon.png" width="120" alt="siyuan-plugin-iconify-emoji"></p>

[![zread](https://img.shields.io/badge/Ask_Zread-_.svg?style=flat&color=00b0aa&labelColor=000000&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTQuOTYxNTYgMS42MDAxSDIuMjQxNTZDMS44ODgxIDEuNjAwMSAxLjYwMTU2IDEuODg2NjQgMS42MDE1NiAyLjI0MDFWNC45NjAxQzEuNjAxNTYgNS4zMTM1NiAxLjg4ODEgNS42MDAxIDIuMjQxNTYgNS42MDAxSDQuOTYxNTZDNS4zMTUwMiA1LjYwMDEgNS42MDE1NiA1LjMxMzU2IDUuNjAxNTYgNC45NjAxVjIuMjQwMUM1LjYwMTU2IDEuODg2NjQgNS4zMTUwMiAxLjYwMDEgNC45NjE1NiAxLjYwMDFaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00Ljk2MTU2IDEwLjM5OTlIMi4yNDE1NkMxLjg4ODEgMTAuMzk5OSAxLjYwMTU2IDEwLjY4NjQgMS42MDE1NiAxMS4wMzk5VjEzLjc1OTlDMS42MDE1NiAxNC4xMTM0IDEuODg4MSAxNC4zOTk5IDIuMjQxNTYgMTQuMzk5OUg0Ljk2MTU2QzUuMzE1MDIgMTQuMzk5OSA1LjYwMTU2IDE0LjExMzQgNS42MDE1NiAxMy43NTk5VjExLjAzOTlDNS42MDE1NiAxMC42ODY0IDUuMzE1MDIgMTAuMzk5OSA0Ljk2MTU2IDEwLjM5OTlaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik0xMy43NTg0IDEuNjAwMUgxMS4wMzg0QzEwLjY4NSAxLjYwMDEgMTAuMzk4NCAxLjg4NjY0IDEwLjM5ODQgMi4yNDAxVjQuOTYwMUMxMC4zOTg0IDUuMzEzNTYgMTAuNjg1IDUuNjAwMSAxMS4wMzg0IDUuNjAwMUgxMy43NTg0QzE0LjExMTkgNS42MDAxIDE0LjM5ODQgNS4zMTM1NiAxNC4zOTg0IDQuOTYwMVYyLjI0MDFDMTQuMzk4NCAxLjg4NjY0IDE0LjExMTkgMS42MDAxIDEzLjc1ODQgMS42MDAxWiIgZmlsbD0iI2ZmZiIvPgo8cGF0aCBkPSJNNCAxMkwxMiA0TDQgMTJaIiBmaWxsPSIjZmZmIi8%2BCjxwYXRoIGQ9Ik00IDEyTDEyIDQiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgo8L3N2Zz4K&logoColor=ffffff)](https://zread.ai/shijianjs/siyuan-plugin-iconify-emoji)
![Downloads](https://img.shields.io/badge/dynamic/json?url=http%3A%2F%2Fbazaar.b3logfile.com%2Fbazaar%2Findex.json&query=%24%5B%22shijianjs%2Fsiyuan-plugin-iconify-emoji%22%5D.downloads&label=Downloads)

[中文](./README_zh_CN.md)

## Description

- [Iconify](https://iconify.design/) is an open-source icon library integration project that contains over 200,000 icons
  and provides complete front-end component libraries and online APIs.
- This plugin integrates Iconify API with SiYuan's custom emoji icon functionality, enabling seamless use of Iconify's
  vast icon ecosystem within SiYuan.

## Usage

1. Install the plugin;
2. The following icon operations are supported:
    - Change icons in the document directory tree
    - Change icons at the top of the document
    - Insert icons into document content
        - Trigger icon insertion by typing something like `:home`
        - After installing the plugin, it takes effect on newly opened document tabs, but not on already opened ones,
          which need to be reopened;
    - Modify icons in document content
        - Only custom icon files can be modified, official emoji font icons cannot be modified;
3. Input search in the search box
    - Iconify search is only triggered when there is input content in the search box, and iconify content will be
      displayed after searching;
    - Two search methods can be configured:
        - iconify official
            - only supports English search of original icon names, other languages (such as Chinese) cannot be found;
        - yesicon
            - supports English + localized language search, such as Chinese and English search.
            - Supported languages: English, 简体中文, Español, 正體中文, Deutsch, 日本語, Français, 한국어, Português
            - Slower response speed, not as smooth as iconify official, please be patient;
4. After finding results, click any icon under the iconify group with the mouse;
    - At this point, the plugin will automatically download the icon to the local `emoji` folder and apply it to the
      corresponding location;
    - Mouse clicking is required, `Enter` key is not supported;

## Plugin Configuration Instructions

### Search Type

**Description**: Two search types for icon API, default is iconify official:

1. iconify official, only supports English search of original icon names, does not support Chinese search;
2. yesicon, supports English + localized language search, such as Chinese and English search, but with slower response
   speed.

Configure the icon search method used by the plugin, which can be switched between two modes to meet search requirements
in different language environments.

### Yesicon Search Language

**Description**: Language used when enabling yesicon search. Yesicon supports English + localized language search,
default is Chinese and English search. Supported languages: English, 简体中文, Español, 正體中文, Deutsch, 日本語,
Français, 한국어, Português

When selecting yesicon as the search method, you can specify the specific search language to be used, supporting
multiple international languages.

### Search Quantity

**Description**: Icon search quantity limit, default 50

Control the maximum number of returned search results to avoid too many results affecting performance.

### Search Debounce

**Description**: Icon search debounce delay, unit milliseconds, default 300 milliseconds, no less than 200 milliseconds

Set the debounce delay time for search input to reduce frequent search requests and improve performance.

### Enable Document Insert Icon

**Description**: Enable document insert icon, triggered by input like `:home`, enabled by default; can be turned off if
it affects input

Control whether to enable the icon quick insert function in documents, triggering icon insertion through specific text
input formats.

### Document Insert New Icon Delay

**Description**: When inserting a new icon in a document, a delay is needed to wait for the icon to save, otherwise it
won't display. Unit milliseconds, default 300 milliseconds, no less than 100 milliseconds

Set the waiting time after inserting a new icon to ensure the icon can be saved and displayed correctly.


## Changelog

| Version | Changes |
|---------|---------|
| v1.3.4 | Fix `:icon` hints (pass the required argument to `hint.getKey`) and reload the emoji config after saving so newly saved icons show up in hints on Linux |
| v1.3.3 | Reuse the Iconify result group container (reuse if present, insert only if absent) instead of removing and re-inserting it, avoiding position jitter caused by other plugins' injected groups |
| v1.3.2 | Switched to Iconify's official API (`getIcon` + `buildIcon` + `iconToHTML`) to generate icon SVG, fixing the 403 block from api.iconify.design; color is now injected via the svg `style` |
| v1.3.0 | Added YesIcon multi-language (e.g., Chinese) search support, switchable between Iconify and YesIcon |
| v1.2.2 | Fixed new icon hint delay configuration |
| v1.2.1 | Added document icon insertion toggle, optimized icon hint trigger logic, fixed search debounce configuration |
| v1.2.0 | Added configurable options for icon search and insertion (search limit, debounce delay, insertion delay), fixed first-time icon display issue |
| v1.1.1 | Version bump |
| v1.1.0 | Implemented icon insertion and modification in document content |
| v1.0.0 | Initial release with Iconify icon search and insertion functionality |



## Credits

- [siyuan](https://github.com/siyuan-note/siyuan)
    - Note-taking platform
- [Iconify](https://iconify.design/)
    - Open source icon collection, API
- [yesicon](https://yesicon.app/)
    - Iconify multilingual search support
- [zuoez02/siyuan-plugin-emoji-enhance](https://github.com/zuoez02/siyuan-plugin-emoji-enhance)
    - SiYuan `Emoji Enhancement` plugin. The main logic of this plugin references the code from this plugin.