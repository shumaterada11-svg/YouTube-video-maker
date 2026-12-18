# 縦型動画制作の作業ガイド

ChatGPT / Codex、Claude、Gemini 共通。最初に README.md と直近の変更を確認してください。

- 物語は `story_maker.py` と `stories/`、解説動画は `video_maker.py` と `video_scripts/` を使います。
- 作画は `toon.py`、外部素材の準備例は `gemini_prompts/wan_high_ep1.md` を参照してください。
- 構文確認は `python -m py_compile story_maker.py video_maker.py toon.py`。台本変更時は `python -m json.tool ファイル名` で確認してください。
- 動画を試作したら字幕の見切れ、音声と映像のずれ、素材の利用条件を確認し、出力動画や未公開素材をコミットに含めないでください。
- APIキーや認証情報はファイルや作業報告に記載しないでください。

## 別のAIに引き継ぐとき

同じ作業ブランチを使い、次の内容をチャットまたはプルリクエストに残してください。

- 目的と作業ブランチ
- 変更したファイルと変更理由
- 確認したこと、未確認のこと
- 次に行う作業
