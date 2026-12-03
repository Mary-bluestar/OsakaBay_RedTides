大阪湾赤潮记录数据库 | Osaka Bay Red Tide Events
资料范围：日本水产厅瀬戸内海漁業調整事務所《瀬戸内海の赤潮》
整理日期：2026-12-02
目录：https://www.jfa.maff.go.jp/setouti/akasio/

一、文件和覆盖范围
osaka_bay_red_tide_events.csv
  647 行，包含 1991–2024 年逐次表的 645 条记录，以及 1971 年正文中可辨认的 2 个示例。
  1971 年的示例不是该年全部事件；1972–1990 年未取得可逐条核对的完整事件明细。
  1991–1993 年已有逐次明细，但未找到可独立对照的「实件数」。
  1994–2024 年每年逐次「海域归属」条数与同一年报的大阪湾「实」栏一致。
  「有记录以来」在此限定为水产厅公开年报，不是大阪湾最早的历史赤潮观测。
  该目录最早是 1971 年，最新列出 2024 年。不要把 2025 年以后未收入理解为零事件。

osaka_bay_red_tide_annual_coverage.csv
  1971–2024 年每年一行，共 54 行。
  official_event_count_jitsu：各年水产厅报告大阪湾「实」栏，跨月份不重复计数。
  official_extended_count_nobe：「延」栏，跨月份可被重复计数。1975–1993 年来自环境省
    基于水产厅年报发布的 Excel 汇编。1994 年以后采用原年报；若两者不同，以原年报为准。
  official_count_legacy：1971–1974 年早期报告中公布的大阪湾发生件数，保留单列，
    不假定计算方法与后期「实」「延」完全相同。
  table_waterbody_event_rows：本库逐次表海域归属记录数。早期无完整逐次表时留空。
  additional_text_only_rows：本次检索额外发现的仅水域文字或事件描述提及大阪湾的记录数。
    扫描年份的 0 意为「本次 OCR 审查未发现」，不保证所有别处的文字提及都可识别。
  两类发生件数不能相加，也不要把「延」填进「实」的缺失值后直接做趋势。
  环境省汇编：https://www.env.go.jp/water/heisa/heisa_net/setouchiNet/seto/g2/g2cat01/akashio/hyo5-1.html

二、纳入和去重
  以报告事件表中的「灘名／海域名」为主，不按 OS、HG 等编号过滤。合并的海域／
  府县栏按表格层次补齐。同行多海域只生成一条记录，例如「大阪湾；播磨灘」。
  也检查「発生水域／海域」与可检索的事件进展文字。若只有这些字段提及大阪湾，
  则分别标记 location_text_only 或 narrative_text_only，不计入官方海域口径。
  本版未确认需要另加的仅文字匹配记录。跨海区列为大阪湾的 6 条已纳入。
  同一年报的「灘別」「発生日順」和按藻种的重复视图不重复入库。
  年报按年重新计入跨年事件：report_year 是年报年份，不一定等于事件第一次出现的年份。
  不应未经逐案核实就做跨年生物学去重。县名是报告单位，不是赤潮的空间界线。

三、事件表字段
  event_id：本版数据库编号；report_event_code：年报府县编号（如 OS-6、HG-1）；
  report_record_number：可确认的年报序号。空白不能解释成编号 0。
  match_scope：waterbody 为官方海域归属；early_narrative_example 为早期个例。
  mention_fields：可定位的大阪湾匹配字段；waterbody 即海域名、location 即发生水域。
  start_date / end_date：可以解析到日的年报日期（YYYY-MM-DD，当地日历）。
  reported_start_text / reported_end_text：原表值或扫描件转录，如只知月份、上旬，
    不编造日。reported_interval_text 保存特别需要解释的原始时间段。
  duration_days_reported：原报天数；与两日期不一致时保留两种信息并标记。
  matching_end_date：卫星匹配用的结束日。原报只有 1 天且未印结束日时用开始日；
    其他不明确情况留空。原报多个表矛盾的情况在 quality_flags 中注明。
  location_jp：报告描述的发生海域；不是坐标、逐日边界或可直接使用的掩膜。
  taxa_reported：报告列出的赤潮构成类群，不强行选一个优势种。历史缩写保留，
    多项以分号隔开；max_cell_density_reported 的排列照录。不能保证每个数都与
    每个藻种一一对应，且原表报告的是细胞密度，不是 Chl-a。
  area_km2：能明确转为数字的报告最大面积；原值也另存。面积未知不是 0。
  fishery_damage_reported / damage_thousand_yen_reported：原始渔业受损标记及千日元金额。
  water_color_reported / depth_reported：来源表列出时收录。
  source_pdf_page / source_url：PDF 阅读器的页码，和页脚的印刷页码可能不同。
  source_row_locator：该页的抽取行定位（不是官方序号）；alternate_source_url：交叉校核来源。
  transcription_method / quality_flags：数据来源和质量标记。

四、分析前必看
  1991–2001、2010–2012 的 273 条来自扫描件。起止时间做了原页核查，
  地名、藻种、细胞数、面积或损害文字仍可能有 OCR 误识别，引用前请点回原页。
  1994-08-25 和 1996-05-14 两条原表的持续天数与起止日不一致，未改写原报。
  2012 年逐海域表把第 78 条终息年写成 2013，但同年报第 22 页按发生日排序的
  表明确为 2012-08-14，也和所报 9 天一致。标准日期采用 2012，保留两处原值和页码。
  2024 年共 12 条：大阪府 OS-1 至 OS-11，另有兵库县 HG-1（4 月 22–24 日）。
  1971–1990 年不适合用本库逐事件绘制季节分布。全期统计反映被调查并报告的
  赤潮，不等于真实发生的全部赤潮。

五、读入
  文件为 UTF-8（含 BOM），方便 Windows Excel 和 pandas 读取。
  pandas 示例：
    e = pd.read_csv("osaka_bay_red_tide_events.csv", encoding="utf-8-sig")
    full_table = e.loc[e["report_year"].between(1991, 2024)]
    official_scope = full_table.loc[full_table["match_scope"].eq("waterbody")]
    satellite = official_scope.loc[official_scope["report_year"].eq(2024)].copy()
    for c in ["start_date", "matching_end_date"]:
        satellite[c] = pd.to_datetime(satellite[c], errors="coerce")
