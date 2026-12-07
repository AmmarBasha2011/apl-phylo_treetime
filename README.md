# مكتبة phylo_treetime للغة APL

مكتبة treetime للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `treetime`.

## التثبيت

```
عمار مكتبة تحميل phylo_treetime
```

أو من داخل مشروعك:

```apl
استورد treetime
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `treetime`، فلازم تكون متسطبة:

```
pip install phylo-treetime
```

## الكلمات اللي بتضيفها

**265 عنصراً عربياً** (الدوال: 230، الثوابت: 35).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `تريتيم_CLI_يو_إنشاء_اوسبيك_جسون` | `treetime.CLI_io.create_auspice_json` | دالة |
| `تريتيم_CLI_يو_اقرأ_يف_فكف` | `treetime.CLI_io.read_if_vcf` | دالة |
| `تريتيم_CLI_يو_اقرأ_ين_DR_مس` | `treetime.CLI_io.read_in_DRMs` | دالة |
| `تريتيم_CLI_يو_برينت_ساف_بلوت_سكيلين` | `treetime.CLI_io.print_save_plot_skyline` | دالة |
| `تريتيم_CLI_يو_بلوت_رت` | `treetime.CLI_io.plot_rtt` | دالة |
| `تريتيم_CLI_يو_جلب_اوتدير` | `treetime.CLI_io.get_outdir` | دالة |
| `تريتيم_CLI_يو_جلب_باسينام` | `treetime.CLI_io.get_basename` | دالة |
| `تريتيم_CLI_يو_يكسبورت_سيكوينسيس_اند_تري` | `treetime.CLI_io.export_sequences_and_tree` | دالة |
| `تريتيم_ا_موديلس_JTT92` | `treetime.aa_models.JTT92` | دالة |
| `تريتيم_ارج_اسيجن_مكس` | `treetime.arg.assign_mccs` | دالة |
| `تريتيم_ارج_بارس_ارج` | `treetime.arg.parse_arg` | دالة |
| `تريتيم_ارج_سيتوب_ارج` | `treetime.arg.setup_arg` | دالة |
| `تريتيم_ارجومينت_بارسير_أضف_الن_جمّع` | `treetime.argument_parser.add_aln_group` | دالة |
| `تريتيم_ارجومينت_بارسير_أضف_انك_ارجومينتس` | `treetime.argument_parser.add_anc_arguments` | دالة |
| `تريتيم_ارجومينت_بارسير_أضف_تسلسل_طول_الن_جمّع` | `treetime.argument_parser.add_seq_len_aln_group` | دالة |
| `تريتيم_ارجومينت_بارسير_أضف_تيميتري_ارجس` | `treetime.argument_parser.add_timetree_args` | دالة |
| `تريتيم_ارجومينت_بارسير_أضف_جتر_ارجومينتس` | `treetime.argument_parser.add_gtr_arguments` | دالة |
| `تريتيم_ارجومينت_بارسير_أضف_ريروت_جمّع` | `treetime.argument_parser.add_reroot_group` | دالة |
| `تريتيم_ارجومينت_بارسير_أضف_كومون_ارجس` | `treetime.argument_parser.add_common_args` | دالة |
| `تريتيم_ارجومينت_بارسير_أضف_وقت_ارجومينتس` | `treetime.argument_parser.add_time_arguments` | دالة |
| `تريتيم_ارجومينت_بارسير_ضبط_افتراضي_سوبارسير` | `treetime.argument_parser.set_default_subparser` | دالة |
| `تريتيم_ارجومينت_بارسير_ماك_بارسير` | `treetime.argument_parser.make_parser` | دالة |
| `تريتيم_برانتش_طول_ينتيربولاتور_برانتش_طول_ينتيربولاتور` | `treetime.branch_len_interpolator.BranchLenInterpolator` | دالة |
| `تريتيم_تري_وقت_خطأ` | `treetime.TreeTimeError` | دالة |
| `تريتيم_تري_وقت_ونكنون_خطأ` | `treetime.TreeTimeUnknownError` | دالة |
| `تريتيم_تريانك_تري_انك` | `treetime.treeanc.TreeAnc` | دالة |
| `تريتيم_تريانك_تري_انك_أضف_برانتش_حالة` | `treetime.treeanc.TreeAnc.add_branch_state` | دالة |
| `تريتيم_تريانك_تري_انك_إجمالي_LH_اند_روت_تسلسل` | `treetime.treeanc.TreeAnc.total_LH_and_root_sequence` | دالة |
| `تريتيم_تريانك_تري_انك_انسيسترال_ليكيليهود` | `treetime.treeanc.TreeAnc.ancestral_likelihood` | دالة |
| `تريتيم_تريانك_تري_انك_برون_شورت_برانتشيس` | `treetime.treeanc.TreeAnc.prune_short_branches` | دالة |
| `تريتيم_تريانك_تري_انك_بريبار_تري` | `treetime.treeanc.TreeAnc.prepare_tree` | دالة |
| `تريتيم_تريانك_تري_انك_بريوردير_ترافيرسال_مارجينال` | `treetime.treeanc.TreeAnc.preorder_traversal_marginal` | دالة |
| `تريتيم_تريانك_تري_انك_بوستوردير_ترافيرسال_مارجينال` | `treetime.treeanc.TreeAnc.postorder_traversal_marginal` | دالة |
| `تريتيم_تريانك_تري_انك_تسلسل` | `treetime.treeanc.TreeAnc.sequence` | دالة |
| `تريتيم_تريانك_تري_انك_تسلسل_LH` | `treetime.treeanc.TreeAnc.sequence_LH` | دالة |
| `تريتيم_تريانك_تري_انك_جلب_برانتش_موتاتيون_ماتريكس` | `treetime.treeanc.TreeAnc.get_branch_mutation_matrix` | دالة |
| `تريتيم_تريانك_تري_انك_جلب_تري_قاموس` | `treetime.treeanc.TreeAnc.get_tree_dict` | دالة |
| `تريتيم_تريانك_تري_انك_جلب_ريكونستروكتيد_اليجنمينت` | `treetime.treeanc.TreeAnc.get_reconstructed_alignment` | دالة |
| `تريتيم_تريانك_تري_انك_ريكوفير_فار_امبيجس` | `treetime.treeanc.TreeAnc.recover_var_ambigs` | دالة |
| `تريتيم_تريانك_تري_انك_ريكونستروكت_انك` | `treetime.treeanc.TreeAnc.reconstruct_anc` | دالة |
| `تريتيم_تريانك_تري_انك_ضبط_جتر` | `treetime.treeanc.TreeAnc.set_gtr` | دالة |
| `تريتيم_تريانك_تري_انك_لوجير` | `treetime.treeanc.TreeAnc.logger` | دالة |
| `تريتيم_تريانك_تري_انك_مارجينال_برانتش_بروفيل` | `treetime.treeanc.TreeAnc.marginal_branch_profile` | دالة |
| `تريتيم_تريانك_تري_انك_وبتيمال_برانتش_طول` | `treetime.treeanc.TreeAnc.optimal_branch_length` | دالة |
| `تريتيم_تريانك_تري_انك_وبتيمال_مارجينال_برانتش_طول` | `treetime.treeanc.TreeAnc.optimal_marginal_branch_length` | دالة |
| `تريتيم_تريانك_تري_انك_وبتيميز_برانتش_طول` | `treetime.treeanc.TreeAnc.optimize_branch_len` | دالة |
| `تريتيم_تريانك_تري_انك_وبتيميز_برانتش_طول_جوينت` | `treetime.treeanc.TreeAnc.optimize_branch_len_joint` | دالة |
| `تريتيم_تريانك_تري_انك_وبتيميز_برانتش_لينجثس_جوينت` | `treetime.treeanc.TreeAnc.optimize_branch_lengths_joint` | دالة |
| `تريتيم_تريانك_تري_انك_وبتيميز_تري` | `treetime.treeanc.TreeAnc.optimize_tree` | دالة |
| `تريتيم_تريانك_تري_انك_وبتيميز_تري_مارجينال` | `treetime.treeanc.TreeAnc.optimize_tree_marginal` | دالة |
| `تريتيم_تريانك_تري_انك_وبتيميز_تسلسل_اند_برانتش_طول` | `treetime.treeanc.TreeAnc.optimize_seq_and_branch_len` | دالة |
| `تريتيم_تريانك_تري_انك_وبتيميز_جتر_معدل` | `treetime.treeanc.TreeAnc.optimize_gtr_rate` | دالة |
| `تريتيم_تريانك_تري_انك_وبتيميز_سيكوينسيس_اند_برانتش_طول` | `treetime.treeanc.TreeAnc.optimize_sequences_and_branch_length` | دالة |
| `تريتيم_تريانك_تري_انك_ينفير_انسيسترال_سيكوينسيس` | `treetime.treeanc.TreeAnc.infer_ancestral_sequences` | دالة |
| `تريتيم_تريانك_تري_انك_ينفير_جتر` | `treetime.treeanc.TreeAnc.infer_gtr` | دالة |
| `تريتيم_تريانك_تري_انك_ينفير_جتر_يتيراتيف` | `treetime.treeanc.TreeAnc.infer_gtr_iterative` | دالة |
| `تريتيم_تريانك_كومبريسيد_تسلسل` | `treetime.treeanc.compressed_sequence` | دالة |
| `تريتيم_تريانك_موتاتيونس` | `treetime.treeanc.mutations` | دالة |
| `تريتيم_تريتيم_بلوت_فس_يرس` | `treetime.treetime.plot_vs_years` | دالة |
| `تريتيم_تريتيم_تري_وقت` | `treetime.treetime.TreeTime` | دالة |
| `تريتيم_تريتيم_تري_وقت_أضف_كوليسينت_موديل` | `treetime.treetime.TreeTime.add_coalescent_model` | دالة |
| `تريتيم_تريتيم_تري_وقت_برينت_له` | `treetime.treetime.TreeTime.print_lh` | دالة |
| `تريتيم_تريتيم_تري_وقت_بلوت_روت_إلى_تيب` | `treetime.treetime.TreeTime.plot_root_to_tip` | دالة |
| `تريتيم_تريتيم_تري_وقت_تراسيلوج_شغّل` | `treetime.treetime.TreeTime.tracelog_run` | دالة |
| `تريتيم_تريتيم_تري_وقت_جينيرات_سوبتري` | `treetime.treetime.TreeTime.generate_subtree` | دالة |
| `تريتيم_تريتيم_تري_وقت_ريروت` | `treetime.treetime.TreeTime.reroot` | دالة |
| `تريتيم_تريتيم_تري_وقت_ريسولف_بوليتوميس` | `treetime.treetime.TreeTime.resolve_polytomies` | دالة |
| `تريتيم_تريتيم_تري_وقت_ريلاكسيد_كلوك` | `treetime.treetime.TreeTime.relaxed_clock` | دالة |
| `تريتيم_تريتيم_تري_وقت_شغّل` | `treetime.treetime.TreeTime.run` | دالة |
| `تريتيم_تريتيم_تري_وقت_كلوك_صفّي` | `treetime.treetime.TreeTime.clock_filter` | دالة |
| `تريتيم_تريتيم_تريتيم_إلى_نيويك` | `treetime.treetime.treetime_to_newick` | دالة |
| `تريتيم_تريتيم_ريدوك_وقت_مارجينال_ارجومينت` | `treetime.treetime.reduce_time_marginal_argument` | دالة |
| `تريتيم_تريريجريسيون_أساس_ريجريسيون` | `treetime.treeregression.base_regression` | دالة |
| `تريتيم_تريريجريسيون_تري_ريجريسيون` | `treetime.treeregression.TreeRegression` | دالة |
| `تريتيم_تريريجريسيون_تري_ريجريسيون_بروباجات_افيراجيس` | `treetime.treeregression.TreeRegression.propagate_averages` | دالة |
| `تريتيم_تريريجريسيون_تري_ريجريسيون_جد_بيست_روت` | `treetime.treeregression.TreeRegression.find_best_root` | دالة |
| `تريتيم_تريريجريسيون_تري_ريجريسيون_ريجريسيون` | `treetime.treeregression.TreeRegression.regression` | دالة |
| `تريتيم_تريريجريسيون_تري_ريجريسيون_ريكورس` | `treetime.treeregression.TreeRegression.recurse` | دالة |
| `تريتيم_تريريجريسيون_تري_ريجريسيون_كلوك_بلوت` | `treetime.treeregression.TreeRegression.clock_plot` | دالة |
| `تريتيم_تريريجريسيون_تري_ريجريسيون_كوف` | `treetime.treeregression.TreeRegression.Cov` | دالة |
| `تريتيم_تريريجريسيون_تري_ريجريسيون_كوف_ينف` | `treetime.treeregression.TreeRegression.CovInv` | دالة |
| `تريتيم_تريريجريسيون_تري_ريجريسيون_وبتيمال_ريروت` | `treetime.treeregression.TreeRegression.optimal_reroot` | دالة |
| `تريتيم_تريريجريسيون_تري_ريجريسيون_يكسبلينيد_فاريانك` | `treetime.treeregression.TreeRegression.explained_variance` | دالة |
| `تريتيم_تسلسل_بيانات_تسلسل_بيانات` | `treetime.sequence_data.SequenceData` | دالة |
| `تريتيم_تسلسل_بيانات_تسلسل_بيانات_تشيك_الفابيت` | `treetime.sequence_data.SequenceData.check_alphabet` | دالة |
| `تريتيم_تسلسل_بيانات_تسلسل_بيانات_ديفيرينسيس` | `treetime.sequence_data.SequenceData.differences` | دالة |
| `تريتيم_تسلسل_بيانات_تسلسل_بيانات_فول_إلى_سبارس_تسلسل` | `treetime.sequence_data.SequenceData.full_to_sparse_sequence` | دالة |
| `تريتيم_تسلسل_بيانات_تسلسل_بيانات_كومبريسيد_إلى_سبارس_تسلسل` | `treetime.sequence_data.SequenceData.compressed_to_sparse_sequence` | دالة |
| `تريتيم_تسلسل_بيانات_تسلسل_بيانات_كومبريسيد_إلى_فول_تسلسل` | `treetime.sequence_data.SequenceData.compressed_to_full_sequence` | دالة |
| `تريتيم_تسلسل_بيانات_تسلسل_بيانات_ماك_كومبريسيد_اليجنمينت` | `treetime.sequence_data.SequenceData.make_compressed_alignment` | دالة |
| `تريتيم_تسلسل_بيانات_تسلسل_بيانات_مولتيبليسيتي` | `treetime.sequence_data.SequenceData.multiplicity` | دالة |
| `تريتيم_تسلسل_بيانات_سيمبل_لوجير` | `treetime.sequence_data.simple_logger` | دالة |
| `تريتيم_تسلسل_وتيلس_بروف_2_تسلسل` | `treetime.seq_utils.prof2seq` | دالة |
| `تريتيم_تسلسل_وتيلس_تسلسل_2_اري` | `treetime.seq_utils.seq2array` | دالة |
| `تريتيم_تسلسل_وتيلس_تسلسل_2_بروف` | `treetime.seq_utils.seq2prof` | دالة |
| `تريتيم_تسلسل_وتيلس_جويس_الفابيت` | `treetime.seq_utils.guess_alphabet` | دالة |
| `تريتيم_تسلسل_وتيلس_مدّد_بروفيل` | `treetime.seq_utils.extend_profile` | دالة |
| `تريتيم_تسلسل_وتيلس_نورماليز_بروفيل` | `treetime.seq_utils.normalize_profile` | دالة |
| `تريتيم_جتر_GTR` | `treetime.gtr.GTR` | دالة |
| `تريتيم_جتر_GTR_اسيجن_جاب_اند_امبيجواوس` | `treetime.gtr.GTR.assign_gap_and_ambiguous` | دالة |
| `تريتيم_جتر_GTR_اسيجن_راتيس` | `treetime.gtr.GTR.assign_rates` | دالة |
| `تريتيم_جتر_GTR_بروب_ت` | `treetime.gtr.GTR.prob_t` | دالة |
| `تريتيم_جتر_GTR_بروب_ت_بروفيليس` | `treetime.gtr.GTR.prob_t_profiles` | دالة |
| `تريتيم_جتر_GTR_بروب_ت_كومبريسيد` | `treetime.gtr.GTR.prob_t_compressed` | دالة |
| `تريتيم_جتر_GTR_بروباجات_بروفيل` | `treetime.gtr.GTR.propagate_profile` | دالة |
| `تريتيم_جتر_GTR_تسلسل_سجل_LH` | `treetime.gtr.GTR.sequence_logLH` | دالة |
| `تريتيم_جتر_GTR_حالة_زوج` | `treetime.gtr.GTR.state_pair` | دالة |
| `تريتيم_جتر_GTR_ساف_إلى_نبز` | `treetime.gtr.GTR.save_to_npz` | دالة |
| `تريتيم_جتر_GTR_ستاندارد` | `treetime.gtr.GTR.standard` | دالة |
| `تريتيم_جتر_GTR_عشوائي` | `treetime.gtr.GTR.random` | دالة |
| `تريتيم_جتر_GTR_فروم_ملف` | `treetime.gtr.GTR.from_file` | دالة |
| `تريتيم_جتر_GTR_كوستوم` | `treetime.gtr.GTR.custom` | دالة |
| `تريتيم_جتر_GTR_متوسط_معدل` | `treetime.gtr.GTR.average_rate` | دالة |
| `تريتيم_جتر_GTR_وبتيمال_ت` | `treetime.gtr.GTR.optimal_t` | دالة |
| `تريتيم_جتر_GTR_وبتيمال_ت_كومبريسيد` | `treetime.gtr.GTR.optimal_t_compressed` | دالة |
| `تريتيم_جتر_GTR_يفولف` | `treetime.gtr.GTR.evolve` | دالة |
| `تريتيم_جتر_GTR_يكسب_قت` | `treetime.gtr.GTR.expQt` | دالة |
| `تريتيم_جتر_GTR_يكسب_قس` | `treetime.gtr.GTR.expQs` | دالة |
| `تريتيم_جتر_GTR_يكسب_قسدس` | `treetime.gtr.GTR.expQsds` | دالة |
| `تريتيم_جتر_GTR_ينفير` | `treetime.gtr.GTR.infer` | دالة |
| `تريتيم_جتر_افج_ترانسيتيون` | `treetime.gtr.avg_transition` | دالة |
| `تريتيم_جتر_سيت_سبيسيفيك_GTR_سيت_سبيسيفيك` | `treetime.gtr_site_specific.GTR_site_specific` | دالة |
| `تريتيم_جتر_سيت_سبيسيفيك_GTR_سيت_سبيسيفيك_اسيجن_راتيس` | `treetime.gtr_site_specific.GTR_site_specific.assign_rates` | دالة |
| `تريتيم_جتر_سيت_سبيسيفيك_GTR_سيت_سبيسيفيك_بروب_ت` | `treetime.gtr_site_specific.GTR_site_specific.prob_t` | دالة |
| `تريتيم_جتر_سيت_سبيسيفيك_GTR_سيت_سبيسيفيك_بروب_ت_كومبريسيد` | `treetime.gtr_site_specific.GTR_site_specific.prop_t_compressed` | دالة |
| `تريتيم_جتر_سيت_سبيسيفيك_GTR_سيت_سبيسيفيك_بروباجات_بروفيل` | `treetime.gtr_site_specific.GTR_site_specific.propagate_profile` | دالة |
| `تريتيم_جتر_سيت_سبيسيفيك_GTR_سيت_سبيسيفيك_عشوائي` | `treetime.gtr_site_specific.GTR_site_specific.random` | دالة |
| `تريتيم_جتر_سيت_سبيسيفيك_GTR_سيت_سبيسيفيك_كوستوم` | `treetime.gtr_site_specific.GTR_site_specific.custom` | دالة |
| `تريتيم_جتر_سيت_سبيسيفيك_GTR_سيت_سبيسيفيك_متوسط_معدل` | `treetime.gtr_site_specific.GTR_site_specific.average_rate` | دالة |
| `تريتيم_جتر_سيت_سبيسيفيك_GTR_سيت_سبيسيفيك_يفولف` | `treetime.gtr_site_specific.GTR_site_specific.evolve` | دالة |
| `تريتيم_جتر_سيت_سبيسيفيك_GTR_سيت_سبيسيفيك_يكسب_قت` | `treetime.gtr_site_specific.GTR_site_specific.expQt` | دالة |
| `تريتيم_جتر_سيت_سبيسيفيك_GTR_سيت_سبيسيفيك_ينفير` | `treetime.gtr_site_specific.GTR_site_specific.infer` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون` | `treetime.distribution.Distribution` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_بروب` | `treetime.distribution.Distribution.prob` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_بروب_ريلاتيف` | `treetime.distribution.Distribution.prob_relative` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_ديفيد` | `treetime.distribution.Distribution.divide` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_شيفتيد_كس` | `treetime.distribution.Distribution.shifted_x` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_فت` | `treetime.distribution.Distribution.fft` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_فرق_فونكتيون` | `treetime.distribution.Distribution.delta_function` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_كالك_فوهم` | `treetime.distribution.Distribution.calc_fwhm` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_كالك_يفيكتيف_سوبورت` | `treetime.distribution.Distribution.calc_effective_support` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_كس_ريسكال` | `treetime.distribution.Distribution.x_rescale` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_مولتيبلي` | `treetime.distribution.Distribution.multiply` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_ينتيجرات` | `treetime.distribution.Distribution.integrate` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_ينتيجرات_ترابيز` | `treetime.distribution.Distribution.integrate_trapez` | دالة |
| `تريتيم_ديستريبوتيون_ديستريبوتيون_ينتيجرات_سيمبسون` | `treetime.distribution.Distribution.integrate_simpson` | دالة |
| `تريتيم_سيقجين_تسلسل_جين` | `treetime.seqgen.SeqGen` | دالة |
| `تريتيم_سيقجين_تسلسل_جين_جلب_الن` | `treetime.seqgen.SeqGen.get_aln` | دالة |
| `تريتيم_سيقجين_تسلسل_جين_عينة_فروم_بروفيل` | `treetime.seqgen.SeqGen.sample_from_profile` | دالة |
| `تريتيم_سيقجين_تسلسل_جين_يفولف` | `treetime.seqgen.SeqGen.evolve` | دالة |
| `تريتيم_فكف_وتيلس_اقرأ_فكف` | `treetime.vcf_utils.read_vcf` | دالة |
| `تريتيم_فكف_وتيلس_اكتب_فكف` | `treetime.vcf_utils.write_vcf` | دالة |
| `تريتيم_فكف_وتيلس_بروسيس_اليجنمينت_ديكتيوناري` | `treetime.vcf_utils.process_alignment_dictionary` | دالة |
| `تريتيم_فكف_وتيلس_بروسيس_سبارس_اليجنمينت` | `treetime.vcf_utils.process_sparse_alignment` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري` | `treetime.clock_tree.ClockTree` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_برانتش_طول_إلى_يرس` | `treetime.clock_tree.ClockTree.branch_length_to_years` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_تاريخ_ونسيرتينتي_دوي_إلى_معدل` | `treetime.clock_tree.ClockTree.date_uncertainty_due_to_rate` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_تيميتري_ليكيليهود` | `treetime.clock_tree.ClockTree.timetree_likelihood` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_جلب_أقصى_بوستيريور_ريجيون` | `treetime.clock_tree.ClockTree.get_max_posterior_region` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_جلب_كلوك_موديل` | `treetime.clock_tree.ClockTree.get_clock_model` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_جلب_كونفيدينك_ينتيرفال` | `treetime.clock_tree.ClockTree.get_confidence_interval` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_سيتوب_تري_ريجريسيون` | `treetime.clock_tree.ClockTree.setup_TreeRegression` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_كالك_معدل_سوسيبتيبيليتي` | `treetime.clock_tree.ClockTree.calc_rate_susceptibility` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_كومبين_كونفيدينك` | `treetime.clock_tree.ClockTree.combine_confidence` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_كونفيرت_داتيس` | `treetime.clock_tree.ClockTree.convert_dates` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_ماك_وقت_تري` | `treetime.clock_tree.ClockTree.make_time_tree` | دالة |
| `تريتيم_كلوك_تري_كلوك_تري_ينيت_تاريخ_كونسترينتس` | `treetime.clock_tree.ClockTree.init_date_constraints` | دالة |
| `تريتيم_كلوك_صفّي_ميثودس_ريسيدوال_صفّي` | `treetime.clock_filter_methods.residual_filter` | دالة |
| `تريتيم_كلوك_صفّي_ميثودس_علم_اوتليرس` | `treetime.clock_filter_methods.flag_outliers` | دالة |
| `تريتيم_كلوك_صفّي_ميثودس_كالكولات_نود_تيمينجس` | `treetime.clock_filter_methods.calculate_node_timings` | دالة |
| `تريتيم_كلوك_صفّي_ميثودس_كوليكت_نود_معلومات` | `treetime.clock_filter_methods.collect_node_info` | دالة |
| `تريتيم_كلوك_صفّي_ميثودس_لوكال_صفّي` | `treetime.clock_filter_methods.local_filter` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت` | `treetime.merger_models.Coalescent` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_إجمالي_LH` | `treetime.merger_models.Coalescent.total_LH` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_إجمالي_ميرجير_معدل` | `treetime.merger_models.Coalescent.total_merger_rate` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_برانتش_ميرجير_معدل` | `treetime.merger_models.Coalescent.branch_merger_rate` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_سكيلين_يمبيريكال` | `treetime.merger_models.Coalescent.skyline_empirical` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_سكيلين_ينفيريد` | `treetime.merger_models.Coalescent.skyline_inferred` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_ضبط_تك` | `treetime.merger_models.Coalescent.set_Tc` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_كالك_برانتش_عدد` | `treetime.merger_models.Coalescent.calc_branch_count` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_كالك_ينتيجرال_ميرجير_معدل` | `treetime.merger_models.Coalescent.calc_integral_merger_rate` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_كوست` | `treetime.merger_models.Coalescent.cost` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_نود_كونتريبوتيون` | `treetime.merger_models.Coalescent.node_contribution` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_وبتيميز_تك` | `treetime.merger_models.Coalescent.optimize_Tc` | دالة |
| `تريتيم_ميرجير_موديلس_كوليسينت_وبتيميز_سكيلين` | `treetime.merger_models.Coalescent.optimize_skyline` | دالة |
| `تريتيم_ميسينج_بيانات_خطأ` | `treetime.MissingDataError` | دالة |
| `تريتيم_نوت_ريدي_خطأ` | `treetime.NotReadyError` | دالة |
| `تريتيم_نود_ينتيربولاتور_نود_ينتيربولاتور` | `treetime.node_interpolator.NodeInterpolator` | دالة |
| `تريتيم_نود_ينتيربولاتور_نود_ينتيربولاتور_التفاف` | `treetime.node_interpolator.NodeInterpolator.convolve` | دالة |
| `تريتيم_نود_ينتيربولاتور_نود_ينتيربولاتور_التفاف_فت` | `treetime.node_interpolator.NodeInterpolator.convolve_fft` | دالة |
| `تريتيم_نوك_موديلس_F81` | `treetime.nuc_models.F81` | دالة |
| `تريتيم_نوك_موديلس_HKY85` | `treetime.nuc_models.HKY85` | دالة |
| `تريتيم_نوك_موديلس_JC69` | `treetime.nuc_models.JC69` | دالة |
| `تريتيم_نوك_موديلس_K80` | `treetime.nuc_models.K80` | دالة |
| `تريتيم_نوك_موديلس_T92` | `treetime.nuc_models.T92` | دالة |
| `تريتيم_نوك_موديلس_TN93` | `treetime.nuc_models.TN93` | دالة |
| `تريتيم_نوك_موديلس_جلب_الفابيت` | `treetime.nuc_models.get_alphabet` | دالة |
| `تريتيم_وتيلس_أدنى_ينتيرب` | `treetime.utils.min_interp` | دالة |
| `تريتيم_وتيلس_امبيجواوس_تاريخ_إلى_تاريخ_مدى` | `treetime.utils.ambiguous_date_to_date_range` | دالة |
| `تريتيم_وتيلس_بارس_داتيس` | `treetime.utils.parse_dates` | دالة |
| `تريتيم_وتيلس_بويلد_نيويك_راكسمل` | `treetime.utils.build_newick_raxml` | دالة |
| `تريتيم_وتيلس_بويلد_نيويك_فاستري` | `treetime.utils.build_newick_fasttree` | دالة |
| `تريتيم_وتيلس_بويلد_نيويك_يقتري` | `treetime.utils.build_newick_iqtree` | دالة |
| `تريتيم_وتيلس_تاريخ_كونفيرسيون` | `treetime.utils.DateConversion` | دالة |
| `تريتيم_وتيلس_تاريخ_كونفيرسيون_إلى_نومدات` | `treetime.utils.DateConversion.to_numdate` | دالة |
| `تريتيم_وتيلس_تاريخ_كونفيرسيون_إلى_يرس` | `treetime.utils.DateConversion.to_years` | دالة |
| `تريتيم_وتيلس_تاريخ_كونفيرسيون_جلب_برانتش_طول` | `treetime.utils.DateConversion.get_branch_len` | دالة |
| `تريتيم_وتيلس_تاريخ_كونفيرسيون_جلب_وقت_قبل_بريسينت` | `treetime.utils.DateConversion.get_time_before_present` | دالة |
| `تريتيم_وتيلس_تاريخ_كونفيرسيون_فروم_ريجريسيون` | `treetime.utils.DateConversion.from_regression` | دالة |
| `تريتيم_وتيلس_تاريخ_كونفيرسيون_كلوك_ديفياتيون` | `treetime.utils.DateConversion.clock_deviation` | دالة |
| `تريتيم_وتيلس_تاريخ_كونفيرسيون_نومدات_فروم_ديست_2_روت` | `treetime.utils.DateConversion.numdate_from_dist2root` | دالة |
| `تريتيم_وتيلس_تاريخ_ووقت_فروم_نوميريك` | `treetime.utils.datetime_from_numeric` | دالة |
| `تريتيم_وتيلس_تري_لياوت` | `treetime.utils.tree_layout` | دالة |
| `تريتيم_وتيلس_تري_ينفيرينك` | `treetime.utils.tree_inference` | دالة |
| `تريتيم_وتيلس_داتيسترينج_فروم_نوميريك` | `treetime.utils.datestring_from_numeric` | دالة |
| `تريتيم_وتيلس_كليب` | `treetime.utils.clip` | دالة |
| `تريتيم_وتيلس_نوميريك_تاريخ` | `treetime.utils.numeric_date` | دالة |
| `تريتيم_وتيلس_وسيط_ينتيرب` | `treetime.utils.median_interp` | دالة |
| `تريتيم_ورابيرس_إنشاء_جتر` | `treetime.wrappers.create_gtr` | دالة |
| `تريتيم_ورابيرس_ارج_وقت_تريس` | `treetime.wrappers.arg_time_trees` | دالة |
| `تريتيم_ورابيرس_اسور_تري` | `treetime.wrappers.assure_tree` | دالة |
| `تريتيم_ورابيرس_انسيسترال_ريكونستروكتيون` | `treetime.wrappers.ancestral_reconstruction` | دالة |
| `تريتيم_ورابيرس_تيميتري` | `treetime.wrappers.timetree` | دالة |
| `تريتيم_ورابيرس_ريكونستروكت_ديسكريت_تريتس` | `treetime.wrappers.reconstruct_discrete_traits` | دالة |
| `تريتيم_ورابيرس_ساف_موليكولار_كلوك` | `treetime.wrappers.save_molecular_clock` | دالة |
| `تريتيم_ورابيرس_سكان_هوموبلاسيس` | `treetime.wrappers.scan_homoplasies` | دالة |
| `تريتيم_ورابيرس_شغّل_تيميتري` | `treetime.wrappers.run_timetree` | دالة |
| `تريتيم_ورابيرس_موجراتيون` | `treetime.wrappers.mugration` | دالة |
| `تريتيم_ورابيرس_يستيمات_كلوك_موديل` | `treetime.wrappers.estimate_clock_model` | دالة |
| `تريتيم_ونكنون_ميثود_خطأ` | `treetime.UnknownMethodError` | دالة |
| `تريتيم_إعداد_BIG_رقم` | `treetime.config.BIG_NUMBER` | ثابت |
| `تريتيم_إعداد_ERROR` | `treetime.config.ERROR` | ثابت |
| `تريتيم_إعداد_FFT_FWHM_GRID_SIZE` | `treetime.config.FFT_FWHM_GRID_SIZE` | ثابت |
| `تريتيم_إعداد_MAX_برانتش_طول` | `treetime.config.MAX_BRANCH_LENGTH` | ثابت |
| `تريتيم_إعداد_MIN_LOG` | `treetime.config.MIN_LOG` | ثابت |
| `تريتيم_إعداد_MIN_برانتش_طول` | `treetime.config.MIN_BRANCH_LENGTH` | ثابت |
| `تريتيم_إعداد_MIN_ينتيجراتيون_PEAK` | `treetime.config.MIN_INTEGRATION_PEAK` | ثابت |
| `تريتيم_إعداد_MU_ALPHA` | `treetime.config.MU_ALPHA` | ثابت |
| `تريتيم_إعداد_MU_BETA` | `treetime.config.MU_BETA` | ثابت |
| `تريتيم_إعداد_NIQD` | `treetime.config.NIQD` | ثابت |
| `تريتيم_إعداد_NODE_GRID_SIZE` | `treetime.config.NODE_GRID_SIZE` | ثابت |
| `تريتيم_إعداد_NODE_GRID_SIZE_FINE` | `treetime.config.NODE_GRID_SIZE_FINE` | ثابت |
| `تريتيم_إعداد_NODE_GRID_SIZE_ROUGH` | `treetime.config.NODE_GRID_SIZE_ROUGH` | ثابت |
| `تريتيم_إعداد_NODE_GRID_SIZE_ULTRA` | `treetime.config.NODE_GRID_SIZE_ULTRA` | ثابت |
| `تريتيم_إعداد_N_ينتيجرال` | `treetime.config.N_INTEGRAL` | ثابت |
| `تريتيم_إعداد_N_ينتيجرال_FINE` | `treetime.config.N_INTEGRAL_FINE` | ثابت |
| `تريتيم_إعداد_N_ينتيجرال_ROUGH` | `treetime.config.N_INTEGRAL_ROUGH` | ثابت |
| `تريتيم_إعداد_N_ينتيجرال_ULTRA` | `treetime.config.N_INTEGRAL_ULTRA` | ثابت |
| `تريتيم_إعداد_OVER_ديسبيرسيون` | `treetime.config.OVER_DISPERSION` | ثابت |
| `تريتيم_إعداد_REL_TOL_PRUNE` | `treetime.config.REL_TOL_PRUNE` | ثابت |
| `تريتيم_إعداد_REL_TOL_ريفين` | `treetime.config.REL_TOL_REFINE` | ثابت |
| `تريتيم_إعداد_TINY_رقم` | `treetime.config.TINY_NUMBER` | ثابت |
| `تريتيم_إعداد_برانتش_GRID_SIZE` | `treetime.config.BRANCH_GRID_SIZE` | ثابت |
| `تريتيم_إعداد_برانتش_GRID_SIZE_FINE` | `treetime.config.BRANCH_GRID_SIZE_FINE` | ثابت |
| `تريتيم_إعداد_برانتش_GRID_SIZE_ROUGH` | `treetime.config.BRANCH_GRID_SIZE_ROUGH` | ثابت |
| `تريتيم_إعداد_برانتش_GRID_SIZE_ULTRA` | `treetime.config.BRANCH_GRID_SIZE_ULTRA` | ثابت |
| `تريتيم_إعداد_برانتش_LEN_بينالتي` | `treetime.config.BRANCH_LEN_PENALTY` | ثابت |
| `تريتيم_إعداد_سوبيرتيني_رقم` | `treetime.config.SUPERTINY_NUMBER` | ثابت |
| `تريتيم_إعداد_سوكسيس` | `treetime.config.SUCCESS` | ثابت |
| `تريتيم_إعداد_فيربوس` | `treetime.config.VERBOSE` | ثابت |
| `تريتيم_إعداد_نينتيجرال` | `treetime.config.NINTEGRAL` | ثابت |
| `تريتيم_ديستريبوتيون_BIG_رقم` | `treetime.distribution.BIG_NUMBER` | ثابت |
| `تريتيم_ديستريبوتيون_MIN_ينتيجراتيون_PEAK` | `treetime.distribution.MIN_INTEGRATION_PEAK` | ثابت |
| `تريتيم_ديستريبوتيون_TINY_رقم` | `treetime.distribution.TINY_NUMBER` | ثابت |
| `تريتيم_نود_ينتيربولاتور_FFT_FWHM_GRID_SIZE` | `treetime.node_interpolator.FFT_FWHM_GRID_SIZE` | ثابت |
