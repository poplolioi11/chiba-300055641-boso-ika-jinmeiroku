# 《房總醫家人名錄》（河崎英齋，千葉大學附屬圖書館亥鼻分館，國書 300055641） / Bōsō ika jinmeiroku — A Directory of Medical Practitioners in the Bōsō Region of Japan (1825)

河崎英齋《房總醫家人名錄》按地域列出江戶後期房總各地的醫家，序署文政八年（1825）。名錄常在同一欄上方記科別，下方記地名和人名，部分另附雙行小字。讀者可用這份名錄查找地方醫師，對照眼科、產科、內外科等稱謂在不同地區的分布。

全冊 29 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Bōsō ika jinmeiroku is a regional directory of medical practitioners in eastern Japan. Its preface is dated 1825. The entries place fields of practice above localities and names, sometimes adding a note in two narrow lines. They offer evidence for the geography of medical work and the terminology of specialization in the late Edo period.

All 29 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25431467) · [系列 DOI](https://doi.org/10.5281/zenodo.25431143) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055641) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055641/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055641-boso-ika-jinmeiroku)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 003 左到 005 右為序。005 左起名錄，027 左到 028 右為跋。003 右寄贈記和版心另見幅註。
- 同一欄分層列科別、地方、人名，也有分區題與承前寫法。欄數不等於人數。查「同所」之類的省文時，請向前對照同組條目。版面索引另記空欄。

〖 〗表示暫讀，□ 表示未辨。逐欄本以〔 〕標小字，以｜分隔雙行。閱讀本依界欄分行，以圓括號標出小字，保留疑讀及原見句讀。 共 330 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

The directory runs from 005 L to 027 R. Check preceding entries for references to the same place. Not every column represents a practitioner. The postface starts on 027 L.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 34 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 44 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 41 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份 AI 讀稿分開留存，再逐欄回圖覆核，記錄改讀與未決理由。按實體界欄分列，並排小字自右向左。保留原書的同前記號，不以推定姓名或地名替換。空欄和後加題記另記。</p><p>Two separate AI readings were checked against the images with decisions logged. The transcription follows the ruled columns and retains repetition signs without expanding names or place references. Empty slots and later marks are noted separately.</p>

## Notes

<p>千葉大學藏 2012080851。館目作「河崎 英斉」，國書作「河崎／英斎」，卷端見「英齋」。第 003 幅右面的昭和寄贈墨記不作成書年代。未附原圖。僅供歷史研究。</p><p>Source DOI 10.20730/300055641, shelfmark 2012080851. The date follows the preface and the Chiba catalogue. The inscription on frame 003 R records a later donation. No scans are included. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《房總醫家人名錄》（河崎英齋，千葉大學附屬圖書館亥鼻分館，國書 300055641） / Bōsō ika jinmeiroku — A Directory of Medical Practitioners in the Bōsō Region of Japan (1825)*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25431467

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055641-boso-ika-jinmeiroku/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
