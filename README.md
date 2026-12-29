# N-EyeTrack
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25734801.svg)](https://doi.org/10.5281/zenodo.25734801)

N-EyeTrack は、日本語の新聞記事を読む際の視線計測データです。公開版は新聞記事の原文を含まないスタンドオフ形式で配布します。

N-EyeTrack is an eye-tracking dataset for reading Japanese newspaper articles. The public release is provided in stand-off format and does not include the original article text.

## データの入手方法 / Data download

[GitHub Releases](https://github.com/masayu-a/N-EyeTrack/releases) で利用するバージョンを開き、Assets の `N-EyeTrack_standoff_v*.zip` をダウンロードしてください。データ本体は Git で管理していないため、`git clone` や GitHub が自動生成する「Source code (zip)」には含まれません。

Choose a version on [GitHub Releases](https://github.com/masayu-a/N-EyeTrack/releases) and download `N-EyeTrack_standoff_v*.zip` from its Assets section. The data files are not tracked in Git and are not included in a Git clone or in GitHub’s automatically generated “Source code (zip)” archive.

## ライセンスとクレジット / License and attribution

公開用視線計測データは [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) で提供します。このライセンスは実験刺激に用いた新聞記事の原文には適用されません。詳細は [LICENSE-DATA.txt](LICENSE-DATA.txt) を参照してください。

The released eye-tracking data are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This license does not apply to the original newspaper articles used as reading stimuli. See [LICENSE-DATA.txt](LICENSE-DATA.txt).

National Institute for Japanese Language and Linguistics (NINJAL), Masayuki Asahara, Mao Mukai, and Masataka Yano

## 収録内容 / Contents

| ファイル（`data/` 以下） / File | 行数（ヘッダーを除く） / Rows |
|---|---:|
| `bunsetsu_units_surprisal_cabocha.tsv` | 10,434 |
| `char_assign_loglik.tsv` | 34,612 |
| `qa_gold_by_trial.tsv` | 488 |
| `output/bunsetsu_reading_times.tsv` | 102,826 |
| `output/fixations_with_metadata.tsv` | 178,557 |
| `output/invalid_input_files.tsv` | 0 |
| `output/scanpath_fixations.tsv` | 178,557 |
| `output/scanpath_transitions.tsv` | 175,166 |
| `output/scanpath_visits.tsv` | 128,435 |
| `output/scanpath_transition_surprisal_diagnostics_frequency_corrected.tsv` | 2 |
| `output/scanpath_transition_surprisal_transitions_frequency_corrected.tsv` | 175,166 |
| `output/scanpath_transition_surprisal_visits_frequency_corrected.tsv` | 128,435 |
| `output/scanpath_visits_scanpath_lm_surprisal_frequency_corrected.tsv` | 128,435 |

上表の行数は各ファイル全体の件数であり、個別の研究で用いた分析対象の件数とは異なる場合があります。
These are the row counts of the distributed files, not necessarily the sample sizes of individual studies.

## データ形式と検証 / Data format and verification

原文・語形・読みなどの文字列列は `__ref` 列に置換され、対応する参照式が `references.json` に収録されています。数値列や順序情報を用いた分析には原文の取得は不要です。
Text-bearing columns are represented as `__ref` columns with expressions in `references.json`. Analyses using numeric and ordering information can be performed without the original articles.

配布 ZIP を展開し、そのディレクトリ内で Python 3.9 以降を用いて検証できます。Linux 等では次を実行してください。
After extracting the ZIP, run these commands from the extracted directory (Python 3.9 or later).

```bash
sha256sum -c SHA256SUMS
python3 verify.py
python3 test_restore.py
```

完全復元には、別途正規の手続きで入手した、マニフェストと一致する `01CaboCha.zip` が必要です。原文は本配布に含まれません。
Exact restoration requires a separately and legitimately acquired `01CaboCha.zip` matching the manifest. The source articles are not part of this distribution.

```bash
python3 restore.py --corpus ../01CaboCha.zip --out ../restored
python3 verify.py --restored ../restored
```

列の定義は配布 ZIP 内の `column_policy.tsv`、`manifest.json` および `data/output/00README_*.md`、検証記録は `VALIDATION.md` を参照してください。
See the files in the release ZIP for the column definitions, dataset manifest, accompanying documentation, and validation report.

## 関連言語資源 / Related language resources

短単位・長単位の頻度関連列には国立国語研究所の『現代日本語書き言葉均衡コーパス』（BCCWJ）語彙表、分類情報には『分類語彙表』の情報が利用されています。

- [BCCWJ 語彙表 / BCCWJ frequency lists](https://clrd.ninjal.ac.jp/bccwj/freq-list.html)（[中納言版 / Chunagon](https://clrd.ninjal.ac.jp/bccwj/bcc-chu.html)）
- [分類語彙表 / Word List by Semantic Principles (WLSP)](https://clrd.ninjal.ac.jp/goihyo.html)

The frequency-related short- and long-unit fields are based on BCCWJ frequency lists, and semantic classification fields use WLSP information. The original resources have their own terms; N-EyeTrack's license does not grant rights in third-party source materials.

## 引用 / Citation

N-EyeTrackを利用した研究では、以下のデータセットを引用してください。

Please cite the following dataset when using N-EyeTrack in your research.

Asahara, M., Mukai, M., & Yano, M. (2026). *N-EyeTrack: Eye-Tracking Data for Japanese Newspaper Reading* (Version 1.0.0) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25734801
