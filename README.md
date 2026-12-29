Last updated: 2026-12-01

# مكتبة joblib للغة APL

الحفظ والتوازي. كلمات عربية للغة APL تلف حزمة Python الحقيقية `joblib`.

## التثبيت

```
عمار مكتبة تحميل joblib
```

أو من داخل مشروعك:

```apl
استورد joblib
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `joblib`، فلازم تكون متسطبة:

```
pip install joblib
```

## الكلمات اللي بتضيفها

**255 عنصراً عربياً** (الدوال: 225، الثوابت: 30).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جوب_ليب_باراليل_باتش_كومبليتيون_استدعاء_باك` | `joblib.parallel.BatchCompletionCallBack` | دالة |
| `جوب_ليب_باراليل_باتش_كومبليتيون_استدعاء_باك_جلب_ستاتوس` | `joblib.parallel.BatchCompletionCallBack.get_status` | دالة |
| `جوب_ليب_باراليل_باتش_كومبليتيون_استدعاء_باك_جلب_نتيجة` | `joblib.parallel.BatchCompletionCallBack.get_result` | دالة |
| `جوب_ليب_باراليل_باتش_كومبليتيون_استدعاء_باك_ريجيستير_جوب` | `joblib.parallel.BatchCompletionCallBack.register_job` | دالة |
| `جوب_ليب_باراليل_باتشيد_كالس` | `joblib.parallel.BatchedCalls` | دالة |
| `جوب_ليب_باراليل_باراليل` | `joblib.parallel.Parallel` | دالة |
| `جوب_ليب_باراليل_باراليل_إعداد` | `joblib.parallel.parallel_config` | دالة |
| `جوب_ليب_باراليل_باراليل_إعداد_ونريجيستير` | `joblib.parallel.parallel_config.unregister` | دالة |
| `جوب_ليب_باراليل_باراليل_باكيند` | `joblib.parallel.parallel_backend` | دالة |
| `جوب_ليب_باراليل_باراليل_برينت_بروجريس` | `joblib.parallel.Parallel.print_progress` | دالة |
| `جوب_ليب_باراليل_باراليل_ديسباتش_التالي` | `joblib.parallel.Parallel.dispatch_next` | دالة |
| `جوب_ليب_باراليل_باراليل_ديسباتش_واحد_باتش` | `joblib.parallel.Parallel.dispatch_one_batch` | دالة |
| `جوب_ليب_باراليل_جلب_اكتيف_باكيند` | `joblib.parallel.get_active_backend` | دالة |
| `جوب_ليب_باراليل_ديليد` | `joblib.parallel.delayed` | دالة |
| `جوب_ليب_باراليل_ريجيستير_باراليل_باكيند` | `joblib.parallel.register_parallel_backend` | دالة |
| `جوب_ليب_باراليل_كبو_عدد` | `joblib.parallel.cpu_count` | دالة |
| `جوب_ليب_باراليل_يفيكتيف_ن_جوبس` | `joblib.parallel.effective_n_jobs` | دالة |
| `جوب_ليب_باكبورتس_فيرسيون` | `joblib.backports.Version` | دالة |
| `جوب_ليب_باكبورتس_لوس_فيرسيون` | `joblib.backports.LooseVersion` | دالة |
| `جوب_ليب_باكبورتس_لوس_فيرسيون_بارس` | `joblib.backports.LooseVersion.parse` | دالة |
| `جوب_ليب_باكبورتس_ماك_ميماب` | `joblib.backports.make_memmap` | دالة |
| `جوب_ليب_بول_بيكلينج_بول` | `joblib.pool.PicklingPool` | دالة |
| `جوب_ليب_بول_كوستوميزابل_بيكلير` | `joblib.pool.CustomizablePickler` | دالة |
| `جوب_ليب_بول_كوستوميزابل_بيكلير_ريجيستير` | `joblib.pool.CustomizablePickler.register` | دالة |
| `جوب_ليب_بول_كوستوميزابل_بيكلينج_كويوي` | `joblib.pool.CustomizablePicklingQueue` | دالة |
| `جوب_ليب_بول_كوستوميزابل_بيكلينج_كويوي_يمبتي` | `joblib.pool.CustomizablePicklingQueue.empty` | دالة |
| `جوب_ليب_بول_ميمابينج_بول` | `joblib.pool.MemmappingPool` | دالة |
| `جوب_ليب_بول_ميمابينج_بول_تيرمينات` | `joblib.pool.MemmappingPool.terminate` | دالة |
| `جوب_ليب_ديسك_احذف_فولدير` | `joblib.disk.delete_folder` | دالة |
| `جوب_ليب_ديسك_ديسك_وسيد` | `joblib.disk.disk_used` | دالة |
| `جوب_ليب_ديسك_رم_سوبديرس` | `joblib.disk.rm_subdirs` | دالة |
| `جوب_ليب_ديسك_مكديرب` | `joblib.disk.mkdirp` | دالة |
| `جوب_ليب_ديسك_ميمستر_إلى_بايتات` | `joblib.disk.memstr_to_bytes` | دالة |
| `جوب_ليب_فونك_ينسبيكت_جلب_فونك_اسم` | `joblib.func_inspect.get_func_name` | دالة |
| `جوب_ليب_فونك_ينسبيكت_جلب_فونك_كود` | `joblib.func_inspect.get_func_code` | دالة |
| `جوب_ليب_فونك_ينسبيكت_صفّي_ارجس` | `joblib.func_inspect.filter_args` | دالة |
| `جوب_ليب_فونك_ينسبيكت_فورمات_استدعاء` | `joblib.func_inspect.format_call` | دالة |
| `جوب_ليب_فونك_ينسبيكت_فورمات_سيجناتور` | `joblib.func_inspect.format_signature` | دالة |
| `جوب_ليب_كومبريسور_BZ_2_كومبريسور_غلاف` | `joblib.compressor.BZ2CompressorWrapper` | دالة |
| `جوب_ليب_كومبريسور_BZ_2_كومبريسور_غلاف_ديكومبريسور_ملف` | `joblib.compressor.BZ2CompressorWrapper.decompressor_file` | دالة |
| `جوب_ليب_كومبريسور_BZ_2_كومبريسور_غلاف_كومبريسور_ملف` | `joblib.compressor.BZ2CompressorWrapper.compressor_file` | دالة |
| `جوب_ليب_كومبريسور_LZMA_كومبريسور_غلاف` | `joblib.compressor.LZMACompressorWrapper` | دالة |
| `جوب_ليب_كومبريسور_LZMA_كومبريسور_غلاف_ديكومبريسور_ملف` | `joblib.compressor.LZMACompressorWrapper.decompressor_file` | دالة |
| `جوب_ليب_كومبريسور_LZMA_كومبريسور_غلاف_كومبريسور_ملف` | `joblib.compressor.LZMACompressorWrapper.compressor_file` | دالة |
| `جوب_ليب_كومبريسور_LZ_4_كومبريسور_غلاف` | `joblib.compressor.LZ4CompressorWrapper` | دالة |
| `جوب_ليب_كومبريسور_LZ_4_كومبريسور_غلاف_ديكومبريسور_ملف` | `joblib.compressor.LZ4CompressorWrapper.decompressor_file` | دالة |
| `جوب_ليب_كومبريسور_LZ_4_كومبريسور_غلاف_كومبريسور_ملف` | `joblib.compressor.LZ4CompressorWrapper.compressor_file` | دالة |
| `جوب_ليب_كومبريسور_XZ_كومبريسور_غلاف` | `joblib.compressor.XZCompressorWrapper` | دالة |
| `جوب_ليب_كومبريسور_بيناري_جزيب_ملف` | `joblib.compressor.BinaryGzipFile` | دالة |
| `جوب_ليب_كومبريسور_بيناري_زليب_ملف` | `joblib.compressor.BinaryZlibFile` | دالة |
| `جوب_ليب_كومبريسور_بيناري_زليب_ملف_أغلق` | `joblib.compressor.BinaryZlibFile.close` | دالة |
| `جوب_ليب_كومبريسور_بيناري_زليب_ملف_ابحث` | `joblib.compressor.BinaryZlibFile.seek` | دالة |
| `جوب_ليب_كومبريسور_بيناري_زليب_ملف_اقرأ` | `joblib.compressor.BinaryZlibFile.read` | دالة |
| `جوب_ليب_كومبريسور_بيناري_زليب_ملف_اكتب` | `joblib.compressor.BinaryZlibFile.write` | دالة |
| `جوب_ليب_كومبريسور_بيناري_زليب_ملف_تيل` | `joblib.compressor.BinaryZlibFile.tell` | دالة |
| `جوب_ليب_كومبريسور_بيناري_زليب_ملف_ريدابل` | `joblib.compressor.BinaryZlibFile.readable` | دالة |
| `جوب_ليب_كومبريسور_بيناري_زليب_ملف_ريدينتو` | `joblib.compressor.BinaryZlibFile.readinto` | دالة |
| `جوب_ليب_كومبريسور_بيناري_زليب_ملف_سيكابل` | `joblib.compressor.BinaryZlibFile.seekable` | دالة |
| `جوب_ليب_كومبريسور_بيناري_زليب_ملف_فيلينو` | `joblib.compressor.BinaryZlibFile.fileno` | دالة |
| `جوب_ليب_كومبريسور_بيناري_زليب_ملف_وريتابل` | `joblib.compressor.BinaryZlibFile.writable` | دالة |
| `جوب_ليب_كومبريسور_جزيب_كومبريسور_غلاف` | `joblib.compressor.GzipCompressorWrapper` | دالة |
| `جوب_ليب_كومبريسور_ريجيستير_كومبريسور` | `joblib.compressor.register_compressor` | دالة |
| `جوب_ليب_كومبريسور_زليب_كومبريسور_غلاف` | `joblib.compressor.ZlibCompressorWrapper` | دالة |
| `جوب_ليب_كومبريسور_كومبريسور_غلاف` | `joblib.compressor.CompressorWrapper` | دالة |
| `جوب_ليب_كومبريسور_كومبريسور_غلاف_ديكومبريسور_ملف` | `joblib.compressor.CompressorWrapper.decompressor_file` | دالة |
| `جوب_ليب_كومبريسور_كومبريسور_غلاف_كومبريسور_ملف` | `joblib.compressor.CompressorWrapper.compressor_file` | دالة |
| `جوب_ليب_لوجير_برينت_وقت` | `joblib.logger.PrintTime` | دالة |
| `جوب_ليب_لوجير_بفورمات` | `joblib.logger.pformat` | دالة |
| `جوب_ليب_لوجير_شورت_فورمات_وقت` | `joblib.logger.short_format_time` | دالة |
| `جوب_ليب_لوجير_فورمات_وقت` | `joblib.logger.format_time` | دالة |
| `جوب_ليب_لوجير_لوجير` | `joblib.logger.Logger` | دالة |
| `جوب_ليب_لوجير_لوجير_ديبوج` | `joblib.logger.Logger.debug` | دالة |
| `جوب_ليب_لوجير_لوجير_فورمات` | `joblib.logger.Logger.format` | دالة |
| `جوب_ليب_لوجير_لوجير_معلومات` | `joblib.logger.Logger.info` | دالة |
| `جوب_ليب_لوجير_لوجير_وارن` | `joblib.logger.Logger.warn` | دالة |
| `جوب_ليب_ميموري_اسينك_ميموريزيد_فونك` | `joblib.memory.AsyncMemorizedFunc` | دالة |
| `جوب_ليب_ميموري_اسينك_ميموريزيد_فونك_استدعاء` | `joblib.memory.AsyncMemorizedFunc.call` | دالة |
| `جوب_ليب_ميموري_اسينك_ميموريزيد_فونك_استدعاء_اند_شيلف` | `joblib.memory.AsyncMemorizedFunc.call_and_shelve` | دالة |
| `جوب_ليب_ميموري_اسينك_نوت_ميموريزيد_فونك` | `joblib.memory.AsyncNotMemorizedFunc` | دالة |
| `جوب_ليب_ميموري_اسينك_نوت_ميموريزيد_فونك_استدعاء_اند_شيلف` | `joblib.memory.AsyncNotMemorizedFunc.call_and_shelve` | دالة |
| `جوب_ليب_ميموري_جوب_ليب_كوليسيون_وارنينج` | `joblib.memory.JobLibCollisionWarning` | دالة |
| `جوب_ليب_ميموري_ريجيستير_ستور_باكيند` | `joblib.memory.register_store_backend` | دالة |
| `جوب_ليب_ميموري_ميموري` | `joblib.memory.Memory` | دالة |
| `جوب_ليب_ميموري_ميموري_امسح` | `joblib.memory.Memory.clear` | دالة |
| `جوب_ليب_ميموري_ميموري_ذاكرة_مؤقتة` | `joblib.memory.Memory.cache` | دالة |
| `جوب_ليب_ميموري_ميموري_ريدوك_حجم` | `joblib.memory.Memory.reduce_size` | دالة |
| `جوب_ليب_ميموري_ميموري_يفال` | `joblib.memory.Memory.eval` | دالة |
| `جوب_ليب_ميموري_ميموريزيد_فونك` | `joblib.memory.MemorizedFunc` | دالة |
| `جوب_ليب_ميموري_ميموريزيد_فونك_استدعاء` | `joblib.memory.MemorizedFunc.call` | دالة |
| `جوب_ليب_ميموري_ميموريزيد_فونك_استدعاء_اند_شيلف` | `joblib.memory.MemorizedFunc.call_and_shelve` | دالة |
| `جوب_ليب_ميموري_ميموريزيد_فونك_امسح` | `joblib.memory.MemorizedFunc.clear` | دالة |
| `جوب_ليب_ميموري_ميموريزيد_فونك_تشيك_استدعاء_ين_ذاكرة_مؤقتة` | `joblib.memory.MemorizedFunc.check_call_in_cache` | دالة |
| `جوب_ليب_ميموري_ميموريزيد_نتيجة` | `joblib.memory.MemorizedResult` | دالة |
| `جوب_ليب_ميموري_ميموريزيد_نتيجة_امسح` | `joblib.memory.MemorizedResult.clear` | دالة |
| `جوب_ليب_ميموري_ميموريزيد_نتيجة_جلب` | `joblib.memory.MemorizedResult.get` | دالة |
| `جوب_ليب_ميموري_نوت_ميموريزيد_فونك` | `joblib.memory.NotMemorizedFunc` | دالة |
| `جوب_ليب_ميموري_نوت_ميموريزيد_فونك_استدعاء` | `joblib.memory.NotMemorizedFunc.call` | دالة |
| `جوب_ليب_ميموري_نوت_ميموريزيد_فونك_استدعاء_اند_شيلف` | `joblib.memory.NotMemorizedFunc.call_and_shelve` | دالة |
| `جوب_ليب_ميموري_نوت_ميموريزيد_فونك_امسح` | `joblib.memory.NotMemorizedFunc.clear` | دالة |
| `جوب_ليب_ميموري_نوت_ميموريزيد_فونك_تشيك_استدعاء_ين_ذاكرة_مؤقتة` | `joblib.memory.NotMemorizedFunc.check_call_in_cache` | دالة |
| `جوب_ليب_ميموري_نوت_ميموريزيد_نتيجة` | `joblib.memory.NotMemorizedResult` | دالة |
| `جوب_ليب_ميموري_نوت_ميموريزيد_نتيجة_امسح` | `joblib.memory.NotMemorizedResult.clear` | دالة |
| `جوب_ليب_ميموري_نوت_ميموريزيد_نتيجة_جلب` | `joblib.memory.NotMemorizedResult.get` | دالة |
| `جوب_ليب_ميموري_يكستراكت_أول_سطر` | `joblib.memory.extract_first_line` | دالة |
| `جوب_ليب_ميموري_ينتهي_بعد` | `joblib.memory.expires_after` | دالة |
| `جوب_ليب_نومبي_بيكل_حمّل` | `joblib.numpy_pickle.load` | دالة |
| `جوب_ليب_نومبي_بيكل_حمّل_تيمبوراري_ميماب` | `joblib.numpy_pickle.load_temporary_memmap` | دالة |
| `جوب_ليب_نومبي_بيكل_فرّغ` | `joblib.numpy_pickle.dump` | دالة |
| `جوب_ليب_نومبي_بيكل_كومبات_ND_اري_غلاف` | `joblib.numpy_pickle_compat.NDArrayWrapper` | دالة |
| `جوب_ليب_نومبي_بيكل_كومبات_ND_اري_غلاف_اقرأ` | `joblib.numpy_pickle_compat.NDArrayWrapper.read` | دالة |
| `جوب_ليب_نومبي_بيكل_كومبات_ZND_اري_غلاف` | `joblib.numpy_pickle_compat.ZNDArrayWrapper` | دالة |
| `جوب_ليب_نومبي_بيكل_كومبات_ZND_اري_غلاف_اقرأ` | `joblib.numpy_pickle_compat.ZNDArrayWrapper.read` | دالة |
| `جوب_ليب_نومبي_بيكل_كومبات_اسبيتيس` | `joblib.numpy_pickle_compat.asbytes` | دالة |
| `جوب_ليب_نومبي_بيكل_كومبات_اضمم_نومبي_ونبيكلير` | `joblib.numpy_pickle_compat.ZipNumpyUnpickler` | دالة |
| `جوب_ليب_نومبي_بيكل_كومبات_اضمم_نومبي_ونبيكلير_حمّل_بويلد` | `joblib.numpy_pickle_compat.ZipNumpyUnpickler.load_build` | دالة |
| `جوب_ليب_نومبي_بيكل_كومبات_اقرأ_زفيل` | `joblib.numpy_pickle_compat.read_zfile` | دالة |
| `جوب_ليب_نومبي_بيكل_كومبات_اكتب_زفيل` | `joblib.numpy_pickle_compat.write_zfile` | دالة |
| `جوب_ليب_نومبي_بيكل_كومبات_حمّل_كومباتيبيليتي` | `joblib.numpy_pickle_compat.load_compatibility` | دالة |
| `جوب_ليب_نومبي_بيكل_كومبات_هيكس_نص` | `joblib.numpy_pickle_compat.hex_str` | دالة |
| `جوب_ليب_نومبي_بيكل_نومبي_اري_غلاف` | `joblib.numpy_pickle.NumpyArrayWrapper` | دالة |
| `جوب_ليب_نومبي_بيكل_نومبي_اري_غلاف_اقرأ` | `joblib.numpy_pickle.NumpyArrayWrapper.read` | دالة |
| `جوب_ليب_نومبي_بيكل_نومبي_اري_غلاف_اقرأ_اري` | `joblib.numpy_pickle.NumpyArrayWrapper.read_array` | دالة |
| `جوب_ليب_نومبي_بيكل_نومبي_اري_غلاف_اقرأ_ماب` | `joblib.numpy_pickle.NumpyArrayWrapper.read_mmap` | دالة |
| `جوب_ليب_نومبي_بيكل_نومبي_اري_غلاف_اكتب_اري` | `joblib.numpy_pickle.NumpyArrayWrapper.write_array` | دالة |
| `جوب_ليب_نومبي_بيكل_نومبي_اري_غلاف_ساف_جلب_نومبي_اري_اليجنمينت_بايتات` | `joblib.numpy_pickle.NumpyArrayWrapper.safe_get_numpy_array_alignment_bytes` | دالة |
| `جوب_ليب_نومبي_بيكل_نومبي_بيكلير` | `joblib.numpy_pickle.NumpyPickler` | دالة |
| `جوب_ليب_نومبي_بيكل_نومبي_بيكلير_ساف` | `joblib.numpy_pickle.NumpyPickler.save` | دالة |
| `جوب_ليب_نومبي_بيكل_نومبي_ونبيكلير` | `joblib.numpy_pickle.NumpyUnpickler` | دالة |
| `جوب_ليب_نومبي_بيكل_نومبي_ونبيكلير_حمّل_بويلد` | `joblib.numpy_pickle.NumpyUnpickler.load_build` | دالة |
| `جوب_ليب_هاشينج_نومبي_هاشير` | `joblib.hashing.NumpyHasher` | دالة |
| `جوب_ليب_هاشينج_نومبي_هاشير_ساف` | `joblib.hashing.NumpyHasher.save` | دالة |
| `جوب_ليب_هاشينج_هاش` | `joblib.hashing.hash` | دالة |
| `جوب_ليب_هاشينج_هاشير` | `joblib.hashing.Hasher` | دالة |
| `جوب_ليب_هاشينج_هاشير_ساف` | `joblib.hashing.Hasher.save` | دالة |
| `جوب_ليب_هاشينج_هاشير_ساف_جلوبال` | `joblib.hashing.Hasher.save_global` | دالة |
| `جوب_ليب_هاشينج_هاشير_ساف_ضبط` | `joblib.hashing.Hasher.save_set` | دالة |
| `جوب_ليب_هاشينج_هاشير_ميمويز` | `joblib.hashing.Hasher.memoize` | دالة |
| `جوب_ليب_هاشينج_هاشير_هاش` | `joblib.hashing.Hasher.hash` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_بروسيس_اوثينتيكاتيون_مفتاح` | `joblib.externals.loky.backend.process.AuthenticationKey` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_بروسيس_لوكي_بروسيس` | `joblib.externals.loky.backend.process.LokyProcess` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_بروسيس_لوكي_ينيت_مين_بروسيس` | `joblib.externals.loky.backend.process.LokyInitMainProcess` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_بوبين_لوكي_بوسيكس_بوبين` | `joblib.externals.loky.backend.popen_loky_posix.Popen` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_بوبين_لوكي_بوسيكس_بوبين_انتظار` | `joblib.externals.loky.backend.popen_loky_posix.Popen.wait` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_بوبين_لوكي_بوسيكس_بوبين_بول` | `joblib.externals.loky.backend.popen_loky_posix.Popen.poll` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_بوبين_لوكي_بوسيكس_بوبين_تيرمينات` | `joblib.externals.loky.backend.popen_loky_posix.Popen.terminate` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_بوبين_لوكي_بوسيكس_بوبين_ثريد_هل_سباونينج` | `joblib.externals.loky.backend.popen_loky_posix.Popen.thread_is_spawning` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_بوبين_لوكي_بوسيكس_بوبين_دوبليكات_فور_تشيلد` | `joblib.externals.loky.backend.popen_loky_posix.Popen.duplicate_for_child` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريدوكتيون_جلب_لوكي_بيكلير` | `joblib.externals.loky.backend.reduction.get_loky_pickler` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريدوكتيون_جلب_لوكي_بيكلير_اسم` | `joblib.externals.loky.backend.reduction.get_loky_pickler_name` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريدوكتيون_دومبس` | `joblib.externals.loky.backend.reduction.dumps` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريدوكتيون_ريجيستير` | `joblib.externals.loky.backend.reduction.register` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريدوكتيون_ضبط_لوكي_بيكلير` | `joblib.externals.loky.backend.reduction.set_loky_pickler` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريدوكتيون_فرّغ` | `joblib.externals.loky.backend.reduction.dump` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريساورك_تراكير_ريساورك_تراكير` | `joblib.externals.loky.backend.resource_tracker.ResourceTracker` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريساورك_تراكير_ريساورك_تراكير_ميب_ونلينك` | `joblib.externals.loky.backend.resource_tracker.ResourceTracker.maybe_unlink` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريساورك_تراكير_سباونف_باسفدس` | `joblib.externals.loky.backend.resource_tracker.spawnv_passfds` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريساورك_تراكير_كلينوب_نوب` | `joblib.externals.loky.backend.resource_tracker.cleanup_noop` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريساورك_تراكير_لوكي_R_قفل` | `joblib.externals.loky.backend.resource_tracker.LokyRLock` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريساورك_تراكير_مين` | `joblib.externals.loky.backend.resource_tracker.main` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سباون_بريبار` | `joblib.externals.loky.backend.spawn.prepare` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سباون_جلب_بريباراتيون_بيانات` | `joblib.externals.loky.backend.spawn.get_preparation_data` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سباون_جلب_يكسيكوتابل` | `joblib.externals.loky.backend.spawn.get_executable` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ستدليب_بي_314_ريساورك_تراكير_ريساورك_تراكير` | `joblib.externals.loky.backend.stdlib_py314_resource_tracker.ResourceTracker` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ستدليب_بي_314_ريساورك_تراكير_ريساورك_تراكير_جيتفد` | `joblib.externals.loky.backend.stdlib_py314_resource_tracker.ResourceTracker.getfd` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ستدليب_بي_314_ريساورك_تراكير_ريساورك_تراكير_ريجيستير` | `joblib.externals.loky.backend.stdlib_py314_resource_tracker.ResourceTracker.register` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ستدليب_بي_314_ريساورك_تراكير_ريساورك_تراكير_ونريجيستير` | `joblib.externals.loky.backend.stdlib_py314_resource_tracker.ResourceTracker.unregister` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ستدليب_بي_314_ريساورك_تراكير_ريساورك_تراكير_ينسور_رونينج` | `joblib.externals.loky.backend.stdlib_py314_resource_tracker.ResourceTracker.ensure_running` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ستدليب_بي_314_ريساورك_تراكير_رينترانت_استدعاء_خطأ` | `joblib.externals.loky.backend.stdlib_py314_resource_tracker.ReentrantCallError` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ستدليب_بي_314_ريساورك_تراكير_كلينوب_نوب` | `joblib.externals.loky.backend.stdlib_py314_resource_tracker.cleanup_noop` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ستدليب_بي_314_ريساورك_تراكير_مين` | `joblib.externals.loky.backend.stdlib_py314_resource_tracker.main` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_R_قفل` | `joblib.externals.loky.backend.synchronize.RLock` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_باونديد_سيمافور` | `joblib.externals.loky.backend.synchronize.BoundedSemaphore` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_سيم_قفل` | `joblib.externals.loky.backend.synchronize.SemLock` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_سيمافور` | `joblib.externals.loky.backend.synchronize.Semaphore` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_سيمافور_جلب_قيمة` | `joblib.externals.loky.backend.synchronize.Semaphore.get_value` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_شرط` | `joblib.externals.loky.backend.synchronize.Condition` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_شرط_انتظار` | `joblib.externals.loky.backend.synchronize.Condition.wait` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_شرط_انتظار_فور` | `joblib.externals.loky.backend.synchronize.Condition.wait_for` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_شرط_نوتيفي` | `joblib.externals.loky.backend.synchronize.Condition.notify` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_شرط_نوتيفي_كل` | `joblib.externals.loky.backend.synchronize.Condition.notify_all` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_قفل` | `joblib.externals.loky.backend.synchronize.Lock` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_يفينت` | `joblib.externals.loky.backend.synchronize.Event` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_يفينت_امسح` | `joblib.externals.loky.backend.synchronize.Event.clear` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_يفينت_انتظار` | `joblib.externals.loky.backend.synchronize.Event.wait` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_يفينت_ضبط` | `joblib.externals.loky.backend.synchronize.Event.set` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_يفينت_هل_ضبط` | `joblib.externals.loky.backend.synchronize.Event.is_set` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_فورك_يكسيك_فورك_يكسيك` | `joblib.externals.loky.backend.fork_exec.fork_exec` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_جلب_بدء_ميثود` | `joblib.externals.loky.backend.context.get_start_method` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_جلب_كونتيكست` | `joblib.externals.loky.backend.context.get_context` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_ضبط_بدء_ميثود` | `joblib.externals.loky.backend.context.set_start_method` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_كبو_عدد` | `joblib.externals.loky.backend.context.cpu_count` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_لوكي_كونتيكست` | `joblib.externals.loky.backend.context.LokyContext` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_لوكي_كونتيكست_R_قفل` | `joblib.externals.loky.backend.context.LokyContext.RLock` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_لوكي_كونتيكست_باونديد_سيمافور` | `joblib.externals.loky.backend.context.LokyContext.BoundedSemaphore` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_لوكي_كونتيكست_سيمافور` | `joblib.externals.loky.backend.context.LokyContext.Semaphore` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_لوكي_كونتيكست_سيمبل_كويوي` | `joblib.externals.loky.backend.context.LokyContext.SimpleQueue` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_لوكي_كونتيكست_شرط` | `joblib.externals.loky.backend.context.LokyContext.Condition` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_لوكي_كونتيكست_قفل` | `joblib.externals.loky.backend.context.LokyContext.Lock` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_لوكي_كونتيكست_كبو_عدد` | `joblib.externals.loky.backend.context.LokyContext.cpu_count` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_لوكي_كونتيكست_كويوي` | `joblib.externals.loky.backend.context.LokyContext.Queue` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_لوكي_كونتيكست_يفينت` | `joblib.externals.loky.backend.context.LokyContext.Event` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كونتيكست_لوكي_ينيت_مين_كونتيكست` | `joblib.externals.loky.backend.context.LokyInitMainContext` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كويويس_سيمبل_كويوي` | `joblib.externals.loky.backend.queues.SimpleQueue` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كويويس_سيمبل_كويوي_أغلق` | `joblib.externals.loky.backend.queues.SimpleQueue.close` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كويويس_سيمبل_كويوي_بوت` | `joblib.externals.loky.backend.queues.SimpleQueue.put` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_كويويس_كويوي` | `joblib.externals.loky.backend.queues.Queue` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_وتيلس_جلب_يكسيتكوديس_تيرميناتيد_وركير` | `joblib.externals.loky.backend.utils.get_exitcodes_terminated_worker` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_وتيلس_ريكورسيف_تيرمينات` | `joblib.externals.loky.backend.utils.recursive_terminate` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_وتيلس_كيل_بروسيس_تري` | `joblib.externals.loky.backend.utils.kill_process_tree` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_بروسيس_يكسيكوتور_بروسيس_بول_يكسيكوتور` | `joblib.externals.loky.process_executor.ProcessPoolExecutor` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_بروسيس_يكسيكوتور_بروسيس_بول_يكسيكوتور_سوبميت` | `joblib.externals.loky.process_executor.ProcessPoolExecutor.submit` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_بروسيس_يكسيكوتور_بروسيس_بول_يكسيكوتور_شوتدون` | `joblib.externals.loky.process_executor.ProcessPoolExecutor.shutdown` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_بروسيس_يكسيكوتور_بروسيس_بول_يكسيكوتور_طبّق` | `joblib.externals.loky.process_executor.ProcessPoolExecutor.map` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_بروسيس_يكسيكوتور_بروكين_بروسيس_بول` | `joblib.externals.loky.process_executor.BrokenProcessPool` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_بروسيس_يكسيكوتور_تيرميناتيد_وركير_خطأ` | `joblib.externals.loky.process_executor.TerminatedWorkerError` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_بروسيس_يكسيكوتور_شوتدون_يكسيكوتور_خطأ` | `joblib.externals.loky.process_executor.ShutdownExecutorError` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_بروسيس_يكسيكوتور_لوكي_ريكورسيون_خطأ` | `joblib.externals.loky.process_executor.LokyRecursionError` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_ريوسابل_يكسيكوتور_جلب_ريوسابل_يكسيكوتور` | `joblib.externals.loky.reusable_executor.get_reusable_executor` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_كلاودبيكل_غلاف_كالابل_وبجيكت_غلاف` | `joblib.externals.loky.cloudpickle_wrapper.CallableObjectWrapper` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_كلاودبيكل_غلاف_كلاودبيكليد_وبجيكت_غلاف` | `joblib.externals.loky.cloudpickle_wrapper.CloudpickledObjectWrapper` | دالة |
| `جوب_ليب_يكستيرنالس_لوكي_كلاودبيكل_غلاف_وراب_نون_بيكلابل_وبجيكتس` | `joblib.externals.loky.cloudpickle_wrapper.wrap_non_picklable_objects` | دالة |
| `جوب_ليب_يكسيكوتور_جلب_ميمابينج_يكسيكوتور` | `joblib.executor.get_memmapping_executor` | دالة |
| `جوب_ليب_يكسيكوتور_ميمابينج_يكسيكوتور` | `joblib.executor.MemmappingExecutor` | دالة |
| `جوب_ليب_يكسيكوتور_ميمابينج_يكسيكوتور_تيرمينات` | `joblib.executor.MemmappingExecutor.terminate` | دالة |
| `جوب_ليب_يكسيكوتور_ميمابينج_يكسيكوتور_جلب_ميمابينج_يكسيكوتور` | `joblib.executor.MemmappingExecutor.get_memmapping_executor` | دالة |
| `جوب_ليب_باراليل_TASK_DONE` | `joblib.parallel.TASK_DONE` | ثابت |
| `جوب_ليب_باراليل_TASK_ERROR` | `joblib.parallel.TASK_ERROR` | ثابت |
| `جوب_ليب_باراليل_TASK_بيندينج` | `joblib.parallel.TASK_PENDING` | ثابت |
| `جوب_ليب_باراليل_افتراضي_باكيند` | `joblib.parallel.DEFAULT_BACKEND` | ثابت |
| `جوب_ليب_باراليل_افتراضي_بروسيس_باكيند` | `joblib.parallel.DEFAULT_PROCESS_BACKEND` | ثابت |
| `جوب_ليب_باراليل_افتراضي_ثريد_باكيند` | `joblib.parallel.DEFAULT_THREAD_BACKEND` | ثابت |
| `جوب_ليب_بول_هيغيست_بروتوكول` | `joblib.pool.HIGHEST_PROTOCOL` | ثابت |
| `جوب_ليب_ديسك_RM_سوبديرس_N_RETRY` | `joblib.disk.RM_SUBDIRS_N_RETRY` | ثابت |
| `جوب_ليب_ديسك_RM_سوبديرس_RETRY_TIME` | `joblib.disk.RM_SUBDIRS_RETRY_TIME` | ثابت |
| `جوب_ليب_كومبريسور_LZ4_NOT_ينستاليد_ERROR` | `joblib.compressor.LZ4_NOT_INSTALLED_ERROR` | ثابت |
| `جوب_ليب_ميموري_FIRST_LINE_TEXT` | `joblib.memory.FIRST_LINE_TEXT` | ثابت |
| `جوب_ليب_نومبي_بيكل_LZ4_NOT_ينستاليد_ERROR` | `joblib.numpy_pickle.LZ4_NOT_INSTALLED_ERROR` | ثابت |
| `جوب_ليب_نومبي_بيكل_NUMPY_ARRAY_اليجنمينت_BYTES` | `joblib.numpy_pickle.NUMPY_ARRAY_ALIGNMENT_BYTES` | ثابت |
| `جوب_ليب_نومبي_بيكل_بوفير_SIZE` | `joblib.numpy_pickle.BUFFER_SIZE` | ثابت |
| `جوب_ليب_نومبي_بيكل_وتيلس_بوفير_SIZE` | `joblib.numpy_pickle_utils.BUFFER_SIZE` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_ALL_كومبليتيد` | `joblib.externals.loky.ALL_COMPLETED` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_FIRST_استثناء` | `joblib.externals.loky.FIRST_EXCEPTION` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_FIRST_كومبليتيد` | `joblib.externals.loky.FIRST_COMPLETED` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريدوكتيون_ENV_LOKY_بيكلير` | `joblib.externals.loky.backend.reduction.ENV_LOKY_PICKLER` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريدوكتيون_افتراضي_ENV` | `joblib.externals.loky.backend.reduction.DEFAULT_ENV` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريدوكتيون_هيغيست_بروتوكول` | `joblib.externals.loky.backend.reduction.HIGHEST_PROTOCOL` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_ريساورك_تراكير_فيربوس` | `joblib.externals.loky.backend.resource_tracker.VERBOSE` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سباون_وينسيرفيك` | `joblib.externals.loky.backend.spawn.WINSERVICE` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سباون_وينيكس` | `joblib.externals.loky.backend.spawn.WINEXE` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_SEM_VALUE_MAX` | `joblib.externals.loky.backend.synchronize.SEM_VALUE_MAX` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_ريكورسيف_MUTEX` | `joblib.externals.loky.backend.synchronize.RECURSIVE_MUTEX` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_باكيند_سينتشرونيز_سيمافور_2` | `joblib.externals.loky.backend.synchronize.SEMAPHORE` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_بروسيس_يكسيكوتور_EXTRA_كويويد_CALLS` | `joblib.externals.loky.process_executor.EXTRA_QUEUED_CALLS` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_بروسيس_يكسيكوتور_MAX_DEPTH` | `joblib.externals.loky.process_executor.MAX_DEPTH` | ثابت |
| `جوب_ليب_يكستيرنالس_لوكي_ريوسابل_يكسيكوتور_EXTRA_كويويد_CALLS` | `joblib.externals.loky.reusable_executor.EXTRA_QUEUED_CALLS` | ثابت |
