Last updated: 2026-12-02

# مكتبة tokenizers للغة APL

تجزئة النصوص السريعة. كلمات عربية للغة APL تلف حزمة Python الحقيقية `tokenizers`.

## التثبيت

```
عمار مكتبة تحميل tokenizers
```

أو من داخل مشروعك:

```apl
استورد tokenizers
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `tokenizers`، فلازم تكون متسطبة:

```
pip install tokenizers
```

## الكلمات اللي بتضيفها

**212 عنصراً عربياً** (الدوال: 212، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مجزئات_اديد_توكين` | `tokenizers.AddedToken` | دالة |
| `مجزئات_بر_توكينيزيد_نص` | `tokenizers.PreTokenizedString` | دالة |
| `مجزئات_بر_توكينيزيد_نص_إلى_ينكودينج` | `tokenizers.PreTokenizedString.to_encoding` | دالة |
| `مجزئات_بر_توكينيزيد_نص_توكينيز` | `tokenizers.PreTokenizedString.tokenize` | دالة |
| `مجزئات_بر_توكينيزيد_نص_جلب_سبليتس` | `tokenizers.PreTokenizedString.get_splits` | دالة |
| `مجزئات_بر_توكينيزيد_نص_قسّم` | `tokenizers.PreTokenizedString.split` | دالة |
| `مجزئات_بر_توكينيزيد_نص_نورماليز` | `tokenizers.PreTokenizedString.normalize` | دالة |
| `مجزئات_بر_توكينيزيرس_بر_توكينيزير` | `tokenizers.pre_tokenizers.PreTokenizer` | دالة |
| `مجزئات_بر_توكينيزيرس_بر_توكينيزير_بر_توكينيز` | `tokenizers.pre_tokenizers.PreTokenizer.pre_tokenize` | دالة |
| `مجزئات_بر_توكينيزيرس_بر_توكينيزير_بر_توكينيز_نص` | `tokenizers.pre_tokenizers.PreTokenizer.pre_tokenize_str` | دالة |
| `مجزئات_بر_توكينيزيرس_بر_توكينيزير_كوستوم` | `tokenizers.pre_tokenizers.PreTokenizer.custom` | دالة |
| `مجزئات_بر_توكينيزيرس_بونكتواتيون` | `tokenizers.pre_tokenizers.Punctuation` | دالة |
| `مجزئات_بر_توكينيزيرس_بيت_ليفيل` | `tokenizers.pre_tokenizers.ByteLevel` | دالة |
| `مجزئات_بر_توكينيزيرس_بيت_ليفيل_الفابيت` | `tokenizers.pre_tokenizers.ByteLevel.alphabet` | دالة |
| `مجزئات_بر_توكينيزيرس_بيرت_بر_توكينيزير` | `tokenizers.pre_tokenizers.BertPreTokenizer` | دالة |
| `مجزئات_بر_توكينيزيرس_تسلسل` | `tokenizers.pre_tokenizers.Sequence` | دالة |
| `مجزئات_بر_توكينيزيرس_ثابت_طول` | `tokenizers.pre_tokenizers.FixedLength` | دالة |
| `مجزئات_بر_توكينيزيرس_حرف_ديليميتير_قسّم` | `tokenizers.pre_tokenizers.CharDelimiterSplit` | دالة |
| `مجزئات_بر_توكينيزيرس_ديجيتس` | `tokenizers.pre_tokenizers.Digits` | دالة |
| `مجزئات_بر_توكينيزيرس_قسّم` | `tokenizers.pre_tokenizers.Split` | دالة |
| `مجزئات_بر_توكينيزيرس_ميتاسباك` | `tokenizers.pre_tokenizers.Metaspace` | دالة |
| `مجزئات_بر_توكينيزيرس_ونيكود_سكريبتس` | `tokenizers.pre_tokenizers.UnicodeScripts` | دالة |
| `مجزئات_بر_توكينيزيرس_وهيتيسباك` | `tokenizers.pre_tokenizers.Whitespace` | دالة |
| `مجزئات_بر_توكينيزيرس_وهيتيسباك_قسّم` | `tokenizers.pre_tokenizers.WhitespaceSplit` | دالة |
| `مجزئات_بروسيسورس_بوست_بروسيسور` | `tokenizers.processors.PostProcessor` | دالة |
| `مجزئات_بروسيسورس_بوست_بروسيسور_بروسيس` | `tokenizers.processors.PostProcessor.process` | دالة |
| `مجزئات_بروسيسورس_بوست_بروسيسور_نوم_سبيسيال_توكينس_إلى_أضف` | `tokenizers.processors.PostProcessor.num_special_tokens_to_add` | دالة |
| `مجزئات_بروسيسورس_بيت_ليفيل` | `tokenizers.processors.ByteLevel` | دالة |
| `مجزئات_بروسيسورس_بيرت_بروسيسينج` | `tokenizers.processors.BertProcessing` | دالة |
| `مجزئات_بروسيسورس_تسلسل` | `tokenizers.processors.Sequence` | دالة |
| `مجزئات_بروسيسورس_تيمبلات_بروسيسينج` | `tokenizers.processors.TemplateProcessing` | دالة |
| `مجزئات_بروسيسورس_روبيرتا_بروسيسينج` | `tokenizers.processors.RobertaProcessing` | دالة |
| `مجزئات_ترينيرس_ب_ترينير` | `tokenizers.trainers.BpeTrainer` | دالة |
| `مجزئات_ترينيرس_ب_ترينير_جلب_كلمة_عدد` | `tokenizers.trainers.BpeTrainer.get_word_count` | دالة |
| `مجزئات_ترينيرس_باريتي_ب_ترينير` | `tokenizers.trainers.ParityBpeTrainer` | دالة |
| `مجزئات_ترينيرس_باريتي_ب_ترينير_ترين_فروم_مكرر` | `tokenizers.trainers.ParityBpeTrainer.train_from_iterator` | دالة |
| `مجزئات_ترينيرس_ترينير` | `tokenizers.trainers.Trainer` | دالة |
| `مجزئات_ترينيرس_كلمة_بيك_ترينير` | `tokenizers.trainers.WordPieceTrainer` | دالة |
| `مجزئات_ترينيرس_كلمة_ليفيل_ترينير` | `tokenizers.trainers.WordLevelTrainer` | دالة |
| `مجزئات_ترينيرس_ونيجرام_ترينير` | `tokenizers.trainers.UnigramTrainer` | دالة |
| `مجزئات_توكين` | `tokenizers.Token` | دالة |
| `مجزئات_توكين_اس_صف` | `tokenizers.Token.as_tuple` | دالة |
| `مجزئات_توكينيزير` | `tokenizers.Tokenizer` | دالة |
| `مجزئات_توكينيزير_أضف_توكينس` | `tokenizers.Tokenizer.add_tokens` | دالة |
| `مجزئات_توكينيزير_أضف_سبيسيال_توكينس` | `tokenizers.Tokenizer.add_special_tokens` | دالة |
| `مجزئات_توكينيزير_إلى_نص` | `tokenizers.Tokenizer.to_str` | دالة |
| `مجزئات_توكينيزير_اسينك_ديكود_باتش` | `tokenizers.Tokenizer.async_decode_batch` | دالة |
| `مجزئات_توكينيزير_اسينك_ينكود` | `tokenizers.Tokenizer.async_encode` | دالة |
| `مجزئات_توكينيزير_اسينك_ينكود_باتش` | `tokenizers.Tokenizer.async_encode_batch` | دالة |
| `مجزئات_توكينيزير_اسينك_ينكود_باتش_فاست` | `tokenizers.Tokenizer.async_encode_batch_fast` | دالة |
| `مجزئات_توكينيزير_بوست_بروسيس` | `tokenizers.Tokenizer.post_process` | دالة |
| `مجزئات_توكينيزير_ترين` | `tokenizers.Tokenizer.train` | دالة |
| `مجزئات_توكينيزير_ترين_فروم_مكرر` | `tokenizers.Tokenizer.train_from_iterator` | دالة |
| `مجزئات_توكينيزير_توكين_إلى_يد` | `tokenizers.Tokenizer.token_to_id` | دالة |
| `مجزئات_توكينيزير_جلب_اديد_توكينس_ديكودير` | `tokenizers.Tokenizer.get_added_tokens_decoder` | دالة |
| `مجزئات_توكينيزير_جلب_فوكاب` | `tokenizers.Tokenizer.get_vocab` | دالة |
| `مجزئات_توكينيزير_جلب_فوكاب_حجم` | `tokenizers.Tokenizer.get_vocab_size` | دالة |
| `مجزئات_توكينيزير_ديكود` | `tokenizers.Tokenizer.decode` | دالة |
| `مجزئات_توكينيزير_ديكود_باتش` | `tokenizers.Tokenizer.decode_batch` | دالة |
| `مجزئات_توكينيزير_ساف` | `tokenizers.Tokenizer.save` | دالة |
| `مجزئات_توكينيزير_فروم_بريترينيد` | `tokenizers.Tokenizer.from_pretrained` | دالة |
| `مجزئات_توكينيزير_فروم_بوفير` | `tokenizers.Tokenizer.from_buffer` | دالة |
| `مجزئات_توكينيزير_فروم_ملف` | `tokenizers.Tokenizer.from_file` | دالة |
| `مجزئات_توكينيزير_فروم_نص` | `tokenizers.Tokenizer.from_str` | دالة |
| `مجزئات_توكينيزير_نو_بادينج` | `tokenizers.Tokenizer.no_padding` | دالة |
| `مجزئات_توكينيزير_نو_ترونكاتيون` | `tokenizers.Tokenizer.no_truncation` | دالة |
| `مجزئات_توكينيزير_نوم_سبيسيال_توكينس_إلى_أضف` | `tokenizers.Tokenizer.num_special_tokens_to_add` | دالة |
| `مجزئات_توكينيزير_يد_إلى_توكين` | `tokenizers.Tokenizer.id_to_token` | دالة |
| `مجزئات_توكينيزير_ينابل_بادينج` | `tokenizers.Tokenizer.enable_padding` | دالة |
| `مجزئات_توكينيزير_ينابل_ترونكاتيون` | `tokenizers.Tokenizer.enable_truncation` | دالة |
| `مجزئات_توكينيزير_ينكود` | `tokenizers.Tokenizer.encode` | دالة |
| `مجزئات_توكينيزير_ينكود_باتش` | `tokenizers.Tokenizer.encode_batch` | دالة |
| `مجزئات_توكينيزير_ينكود_باتش_فاست` | `tokenizers.Tokenizer.encode_batch_fast` | دالة |
| `مجزئات_تولس_فيسواليزير_HTML_بودي` | `tokenizers.tools.visualizer.HTMLBody` | دالة |
| `مجزئات_تولس_فيسواليزير_اليجنيد` | `tokenizers.tools.visualizer.Aligned` | دالة |
| `مجزئات_تولس_فيسواليزير_انوتاتيون` | `tokenizers.tools.visualizer.Annotation` | دالة |
| `مجزئات_تولس_فيسواليزير_حرف_حالة` | `tokenizers.tools.visualizer.CharState` | دالة |
| `مجزئات_تولس_فيسواليزير_حرف_حالة_قسّم_مفتاح` | `tokenizers.tools.visualizer.CharState.partition_key` | دالة |
| `مجزئات_تولس_فيسواليزير_حرف_حالة_مفتاح` | `tokenizers.tools.visualizer.CharStateKey` | دالة |
| `مجزئات_تولس_فيسواليزير_ينكودينج_فيسواليزير` | `tokenizers.tools.visualizer.EncodingVisualizer` | دالة |
| `مجزئات_تولس_فيسواليزير_ينكودينج_فيسواليزير_كالكولات_لابيل_كولورس` | `tokenizers.tools.visualizer.EncodingVisualizer.calculate_label_colors` | دالة |
| `مجزئات_تولس_فيسواليزير_ينكودينج_فيسواليزير_كونسيكوتيف_تشارس_إلى_هتمل` | `tokenizers.tools.visualizer.EncodingVisualizer.consecutive_chars_to_html` | دالة |
| `مجزئات_ديكوديرس_BPE_ديكودير` | `tokenizers.decoders.BPEDecoder` | دالة |
| `مجزئات_ديكوديرس_CTC` | `tokenizers.decoders.CTC` | دالة |
| `مجزئات_ديكوديرس_بيت_فالباك` | `tokenizers.decoders.ByteFallback` | دالة |
| `مجزئات_ديكوديرس_بيت_ليفيل` | `tokenizers.decoders.ByteLevel` | دالة |
| `مجزئات_ديكوديرس_تسلسل` | `tokenizers.decoders.Sequence` | دالة |
| `مجزئات_ديكوديرس_ديكود_تدفق` | `tokenizers.decoders.DecodeStream` | دالة |
| `مجزئات_ديكوديرس_ديكود_تدفق_ستيب` | `tokenizers.decoders.DecodeStream.step` | دالة |
| `مجزئات_ديكوديرس_ديكودير` | `tokenizers.decoders.Decoder` | دالة |
| `مجزئات_ديكوديرس_ديكودير_ديكود` | `tokenizers.decoders.Decoder.decode` | دالة |
| `مجزئات_ديكوديرس_ديكودير_كوستوم` | `tokenizers.decoders.Decoder.custom` | دالة |
| `مجزئات_ديكوديرس_ريبلاك` | `tokenizers.decoders.Replace` | دالة |
| `مجزئات_ديكوديرس_ستريب` | `tokenizers.decoders.Strip` | دالة |
| `مجزئات_ديكوديرس_فوس` | `tokenizers.decoders.Fuse` | دالة |
| `مجزئات_ديكوديرس_كلمة_بيك` | `tokenizers.decoders.WordPiece` | دالة |
| `مجزئات_ديكوديرس_ميتاسباك` | `tokenizers.decoders.Metaspace` | دالة |
| `مجزئات_ريجيكس` | `tokenizers.Regex` | دالة |
| `مجزئات_قسّم_ديليميتير_بيهافيور` | `tokenizers.SplitDelimiterBehavior` | دالة |
| `مجزئات_موديلس_BPE` | `tokenizers.models.BPE` | دالة |
| `مجزئات_موديلس_BPE_اقرأ_ملف` | `tokenizers.models.BPE.read_file` | دالة |
| `مجزئات_موديلس_BPE_فروم_ملف` | `tokenizers.models.BPE.from_file` | دالة |
| `مجزئات_موديلس_كلمة_بيك` | `tokenizers.models.WordPiece` | دالة |
| `مجزئات_موديلس_كلمة_بيك_اقرأ_ملف` | `tokenizers.models.WordPiece.read_file` | دالة |
| `مجزئات_موديلس_كلمة_بيك_فروم_ملف` | `tokenizers.models.WordPiece.from_file` | دالة |
| `مجزئات_موديلس_كلمة_ليفيل` | `tokenizers.models.WordLevel` | دالة |
| `مجزئات_موديلس_كلمة_ليفيل_اقرأ_ملف` | `tokenizers.models.WordLevel.read_file` | دالة |
| `مجزئات_موديلس_كلمة_ليفيل_فروم_ملف` | `tokenizers.models.WordLevel.from_file` | دالة |
| `مجزئات_موديلس_موديل` | `tokenizers.models.Model` | دالة |
| `مجزئات_موديلس_موديل_توكين_إلى_يد` | `tokenizers.models.Model.token_to_id` | دالة |
| `مجزئات_موديلس_موديل_توكينيز` | `tokenizers.models.Model.tokenize` | دالة |
| `مجزئات_موديلس_موديل_جلب_ترينير` | `tokenizers.models.Model.get_trainer` | دالة |
| `مجزئات_موديلس_موديل_ساف` | `tokenizers.models.Model.save` | دالة |
| `مجزئات_موديلس_موديل_يد_إلى_توكين` | `tokenizers.models.Model.id_to_token` | دالة |
| `مجزئات_موديلس_ونيجرام` | `tokenizers.models.Unigram` | دالة |
| `مجزئات_نورماليزيد_نص` | `tokenizers.NormalizedString` | دالة |
| `مجزئات_نورماليزيد_نص_ألحق` | `tokenizers.NormalizedString.append` | دالة |
| `مجزئات_نورماليزيد_نص_امسح` | `tokenizers.NormalizedString.clear` | دالة |
| `مجزئات_نورماليزيد_نص_بريبيند` | `tokenizers.NormalizedString.prepend` | دالة |
| `مجزئات_نورماليزيد_نص_رستريب` | `tokenizers.NormalizedString.rstrip` | دالة |
| `مجزئات_نورماليزيد_نص_ريبلاك` | `tokenizers.NormalizedString.replace` | دالة |
| `مجزئات_نورماليزيد_نص_ستريب` | `tokenizers.NormalizedString.strip` | دالة |
| `مجزئات_نورماليزيد_نص_شريحة` | `tokenizers.NormalizedString.slice` | دالة |
| `مجزئات_نورماليزيد_نص_صفّي` | `tokenizers.NormalizedString.filter` | دالة |
| `مجزئات_نورماليزيد_نص_طبّق` | `tokenizers.NormalizedString.map` | دالة |
| `مجزئات_نورماليزيد_نص_فور_يتش` | `tokenizers.NormalizedString.for_each` | دالة |
| `مجزئات_نورماليزيد_نص_قسّم` | `tokenizers.NormalizedString.split` | دالة |
| `مجزئات_نورماليزيد_نص_لستريب` | `tokenizers.NormalizedString.lstrip` | دالة |
| `مجزئات_نورماليزيد_نص_لويركاس` | `tokenizers.NormalizedString.lowercase` | دالة |
| `مجزئات_نورماليزيد_نص_نفد` | `tokenizers.NormalizedString.nfd` | دالة |
| `مجزئات_نورماليزيد_نص_نفك` | `tokenizers.NormalizedString.nfc` | دالة |
| `مجزئات_نورماليزيد_نص_نفك_2` | `tokenizers.NormalizedString.nfkc` | دالة |
| `مجزئات_نورماليزيد_نص_نفكد` | `tokenizers.NormalizedString.nfkd` | دالة |
| `مجزئات_نورماليزيد_نص_وبيركاس` | `tokenizers.NormalizedString.uppercase` | دالة |
| `مجزئات_نورماليزيرس_NFC` | `tokenizers.normalizers.NFC` | دالة |
| `مجزئات_نورماليزيرس_NFD` | `tokenizers.normalizers.NFD` | دالة |
| `مجزئات_نورماليزيرس_NFKC` | `tokenizers.normalizers.NFKC` | دالة |
| `مجزئات_نورماليزيرس_NFKD` | `tokenizers.normalizers.NFKD` | دالة |
| `مجزئات_نورماليزيرس_بريبيند` | `tokenizers.normalizers.Prepend` | دالة |
| `مجزئات_نورماليزيرس_بريكومبيليد` | `tokenizers.normalizers.Precompiled` | دالة |
| `مجزئات_نورماليزيرس_بيت_ليفيل` | `tokenizers.normalizers.ByteLevel` | دالة |
| `مجزئات_نورماليزيرس_بيرت_نورماليزير` | `tokenizers.normalizers.BertNormalizer` | دالة |
| `مجزئات_نورماليزيرس_تسلسل` | `tokenizers.normalizers.Sequence` | دالة |
| `مجزئات_نورماليزيرس_ريبلاك` | `tokenizers.normalizers.Replace` | دالة |
| `مجزئات_نورماليزيرس_ستريب` | `tokenizers.normalizers.Strip` | دالة |
| `مجزئات_نورماليزيرس_ستريب_اكسينتس` | `tokenizers.normalizers.StripAccents` | دالة |
| `مجزئات_نورماليزيرس_لويركاس` | `tokenizers.normalizers.Lowercase` | دالة |
| `مجزئات_نورماليزيرس_نمت` | `tokenizers.normalizers.Nmt` | دالة |
| `مجزئات_نورماليزيرس_نورماليزير` | `tokenizers.normalizers.Normalizer` | دالة |
| `مجزئات_نورماليزيرس_نورماليزير_كوستوم` | `tokenizers.normalizers.Normalizer.custom` | دالة |
| `مجزئات_نورماليزيرس_نورماليزير_نورماليز` | `tokenizers.normalizers.Normalizer.normalize` | دالة |
| `مجزئات_نورماليزيرس_نورماليزير_نورماليز_نص` | `tokenizers.normalizers.Normalizer.normalize_str` | دالة |
| `مجزئات_نورماليزيرس_ونيكود_نورماليزير_فروم_نص` | `tokenizers.normalizers.unicode_normalizer_from_str` | دالة |
| `مجزئات_وفسيت_ريفيرينتيال` | `tokenizers.OffsetReferential` | دالة |
| `مجزئات_وفسيت_نوع` | `tokenizers.OffsetType` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير` | `tokenizers.implementations.base_tokenizer.BaseTokenizer` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_أضف_توكينس` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.add_tokens` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_أضف_سبيسيال_توكينس` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.add_special_tokens` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_إلى_نص` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.to_str` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_اسينك_ديكود_باتش` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.async_decode_batch` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_اسينك_ينكود_باتش` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.async_encode_batch` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_اسينك_ينكود_باتش_فاست` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.async_encode_batch_fast` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_بوست_بروسيس` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.post_process` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_توكين_إلى_يد` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.token_to_id` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_جلب_اديد_توكينس_ديكودير` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.get_added_tokens_decoder` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_جلب_فوكاب` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.get_vocab` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_جلب_فوكاب_حجم` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.get_vocab_size` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_ديكود` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.decode` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_ديكود_باتش` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.decode_batch` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_ساف` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.save` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_ساف_موديل` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.save_model` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_نو_بادينج` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.no_padding` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_نو_ترونكاتيون` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.no_truncation` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_نورماليز` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.normalize` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_نوم_سبيسيال_توكينس_إلى_أضف` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.num_special_tokens_to_add` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_يد_إلى_توكين` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.id_to_token` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_ينابل_بادينج` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.enable_padding` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_ينابل_ترونكاتيون` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.enable_truncation` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_ينكود` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.encode` | دالة |
| `مجزئات_يمبليمينتاتيونس_أساس_توكينيزير_أساس_توكينيزير_ينكود_باتش` | `tokenizers.implementations.base_tokenizer.BaseTokenizer.encode_batch` | دالة |
| `مجزئات_يمبليمينتاتيونس_بيت_ليفيل_ب_بيت_ليفيل_BPE_توكينيزير` | `tokenizers.implementations.byte_level_bpe.ByteLevelBPETokenizer` | دالة |
| `مجزئات_يمبليمينتاتيونس_بيت_ليفيل_ب_بيت_ليفيل_BPE_توكينيزير_ترين` | `tokenizers.implementations.byte_level_bpe.ByteLevelBPETokenizer.train` | دالة |
| `مجزئات_يمبليمينتاتيونس_بيت_ليفيل_ب_بيت_ليفيل_BPE_توكينيزير_ترين_فروم_مكرر` | `tokenizers.implementations.byte_level_bpe.ByteLevelBPETokenizer.train_from_iterator` | دالة |
| `مجزئات_يمبليمينتاتيونس_بيت_ليفيل_ب_بيت_ليفيل_BPE_توكينيزير_فروم_ملف` | `tokenizers.implementations.byte_level_bpe.ByteLevelBPETokenizer.from_file` | دالة |
| `مجزئات_يمبليمينتاتيونس_بيرت_وردبيك_بيرت_كلمة_بيك_توكينيزير` | `tokenizers.implementations.bert_wordpiece.BertWordPieceTokenizer` | دالة |
| `مجزئات_يمبليمينتاتيونس_بيرت_وردبيك_بيرت_كلمة_بيك_توكينيزير_ترين` | `tokenizers.implementations.bert_wordpiece.BertWordPieceTokenizer.train` | دالة |
| `مجزئات_يمبليمينتاتيونس_بيرت_وردبيك_بيرت_كلمة_بيك_توكينيزير_ترين_فروم_مكرر` | `tokenizers.implementations.bert_wordpiece.BertWordPieceTokenizer.train_from_iterator` | دالة |
| `مجزئات_يمبليمينتاتيونس_بيرت_وردبيك_بيرت_كلمة_بيك_توكينيزير_فروم_ملف` | `tokenizers.implementations.bert_wordpiece.BertWordPieceTokenizer.from_file` | دالة |
| `مجزئات_يمبليمينتاتيونس_حرف_ليفيل_ب_حرف_BPE_توكينيزير` | `tokenizers.implementations.char_level_bpe.CharBPETokenizer` | دالة |
| `مجزئات_يمبليمينتاتيونس_حرف_ليفيل_ب_حرف_BPE_توكينيزير_ترين` | `tokenizers.implementations.char_level_bpe.CharBPETokenizer.train` | دالة |
| `مجزئات_يمبليمينتاتيونس_حرف_ليفيل_ب_حرف_BPE_توكينيزير_ترين_فروم_مكرر` | `tokenizers.implementations.char_level_bpe.CharBPETokenizer.train_from_iterator` | دالة |
| `مجزئات_يمبليمينتاتيونس_حرف_ليفيل_ب_حرف_BPE_توكينيزير_فروم_ملف` | `tokenizers.implementations.char_level_bpe.CharBPETokenizer.from_file` | دالة |
| `مجزئات_يمبليمينتاتيونس_سينتينسيبيك_ب_سينتينك_بيك_BPE_توكينيزير` | `tokenizers.implementations.sentencepiece_bpe.SentencePieceBPETokenizer` | دالة |
| `مجزئات_يمبليمينتاتيونس_سينتينسيبيك_ب_سينتينك_بيك_BPE_توكينيزير_ترين` | `tokenizers.implementations.sentencepiece_bpe.SentencePieceBPETokenizer.train` | دالة |
| `مجزئات_يمبليمينتاتيونس_سينتينسيبيك_ب_سينتينك_بيك_BPE_توكينيزير_ترين_فروم_مكرر` | `tokenizers.implementations.sentencepiece_bpe.SentencePieceBPETokenizer.train_from_iterator` | دالة |
| `مجزئات_يمبليمينتاتيونس_سينتينسيبيك_ب_سينتينك_بيك_BPE_توكينيزير_فروم_ملف` | `tokenizers.implementations.sentencepiece_bpe.SentencePieceBPETokenizer.from_file` | دالة |
| `مجزئات_يمبليمينتاتيونس_سينتينسيبيك_ونيجرام_سينتينك_بيك_ونيجرام_توكينيزير` | `tokenizers.implementations.sentencepiece_unigram.SentencePieceUnigramTokenizer` | دالة |
| `مجزئات_يمبليمينتاتيونس_سينتينسيبيك_ونيجرام_سينتينك_بيك_ونيجرام_توكينيزير_ترين` | `tokenizers.implementations.sentencepiece_unigram.SentencePieceUnigramTokenizer.train` | دالة |
| `مجزئات_يمبليمينتاتيونس_سينتينسيبيك_ونيجرام_سينتينك_بيك_ونيجرام_توكينيزير_ترين_فروم_مكرر` | `tokenizers.implementations.sentencepiece_unigram.SentencePieceUnigramTokenizer.train_from_iterator` | دالة |
| `مجزئات_يمبليمينتاتيونس_سينتينسيبيك_ونيجرام_سينتينك_بيك_ونيجرام_توكينيزير_فروم_سبم` | `tokenizers.implementations.sentencepiece_unigram.SentencePieceUnigramTokenizer.from_spm` | دالة |
| `مجزئات_ينكودينج` | `tokenizers.Encoding` | دالة |
| `مجزئات_ينكودينج_ترونكات` | `tokenizers.Encoding.truncate` | دالة |
| `مجزئات_ينكودينج_توكين_إلى_تسلسل` | `tokenizers.Encoding.token_to_sequence` | دالة |
| `مجزئات_ينكودينج_توكين_إلى_تشارس` | `tokenizers.Encoding.token_to_chars` | دالة |
| `مجزئات_ينكودينج_توكين_إلى_كلمة` | `tokenizers.Encoding.token_to_word` | دالة |
| `مجزئات_ينكودينج_حرف_إلى_توكين` | `tokenizers.Encoding.char_to_token` | دالة |
| `مجزئات_ينكودينج_حرف_إلى_كلمة` | `tokenizers.Encoding.char_to_word` | دالة |
| `مجزئات_ينكودينج_حشو` | `tokenizers.Encoding.pad` | دالة |
| `مجزئات_ينكودينج_ضبط_تسلسل_يد` | `tokenizers.Encoding.set_sequence_id` | دالة |
| `مجزئات_ينكودينج_كلمة_إلى_تشارس` | `tokenizers.Encoding.word_to_chars` | دالة |
| `مجزئات_ينكودينج_كلمة_إلى_توكينس` | `tokenizers.Encoding.word_to_tokens` | دالة |
| `مجزئات_ينكودينج_ميرج` | `tokenizers.Encoding.merge` | دالة |
