# Option Index

Find any YAML option alphabetically. Each option links directly to its row in the matching configuration reference.

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [X](#x) · [Y](#y) · [Z](#z) · [New in v4.05](#new-in-v405) · [New in v4.04](#new-in-v404) · [New in v4.03](#new-in-v403)

## A

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`aggregate_func`](Entity-Settings#option-aggregate_func) | Entity | [Basic](Entity-Settings#basic) | string | `"avg"` |
| [`align_header`](General-Settings#option-align_header) | General Settings | [Card](General-Settings#card) | string | `"default"` |
| [`align_state`](Entity-Settings#option-align_state) | Entity | [State Row](Entity-Settings#state-row) | string | `"left"` |
| [`animate_graph`](General-Settings#option-animate_graph) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`annotations`](General-Settings#option-annotations) | General Settings | [Overlay](General-Settings#overlay) | list | `[]` |
| [`attribute`](Entity-Settings#option-attribute) | Entity | [Basic](Entity-Settings#basic) | string | `null` |
| [`attribute_list_position`](General-Settings#option-attribute_list_position) | General Settings | [Overlay](General-Settings#overlay) | string | `"left"` |
| [`auto_hide`](Entity-Settings#option-auto_hide) | Entity | [Graph](Entity-Settings#graph) | boolean | `false` |
| [`auto_hide_entities`](General-Settings#option-auto_hide_entities) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`auto_hide_from_legend`](General-Settings#option-auto_hide_from_legend) *(v2026.12.2)* | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`auto_hide_threshold`](Entity-Settings#option-auto_hide_threshold) *(v2026.12.1)* | Entity | [Graph](Entity-Settings#graph) | string | `null` |
| [`auto_hide_threshold`](General-Settings#option-auto_hide_threshold) *(v2026.12.1)* | General Settings | [Chart](General-Settings#chart) | string | `null` |
| [`auto_scale_points`](General-Settings#option-auto_scale_points) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`auto_scale_rules`](General-Settings#option-auto_scale_rules) | General Settings | [Chart](General-Settings#chart) | list | `null` |
| [`axis_style`](General-Settings#option-axis_style) *(v4.03, widened in v4.04)* | General Settings | [X Axis](General-Settings#x-axis) | string | `"subtle"` |

## B

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`bar_corner_radius`](General-Settings#option-bar_corner_radius) *(v4.03)* | General Settings | [Chart](General-Settings#chart) | number | `null` (auto) |
| [`bar_spacing`](General-Settings#option-bar_spacing) | General Settings | [Chart](General-Settings#chart) | number | `4` |
| [`battery_entity`](General-Settings#option-battery_entity) | General Settings | [Overlay](General-Settings#overlay) | string | `null` |
| [`battery_low_threshold`](General-Settings#option-battery_low_threshold) | General Settings | [Overlay](General-Settings#overlay) | string/number | `20` |
| [`break_on_null`](Entity-Settings#option-break_on_null) | Entity | [Graph](Entity-Settings#graph) | boolean | `false` |
| [`brush_zoom`](General-Settings#option-brush_zoom) | General Settings | [Overlay](General-Settings#overlay) | boolean | `true` |

## C

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`card_background_blur`](General-Settings#option-card_background_blur) | General Settings | [Card](General-Settings#card) | number | `null` |
| [`card_background_color`](General-Settings#option-card_background_color) | General Settings | [Card](General-Settings#card) | color | `null` |
| [`card_background_image`](General-Settings#option-card_background_image) | General Settings | [Card](General-Settings#card) | string | `null` |
| [`card_border`](General-Settings#option-card_border) | General Settings | [Card](General-Settings#card) | boolean | `true` |
| [`card_border_color`](General-Settings#option-card_border_color) | General Settings | [Card](General-Settings#card) | color | `null` |
| [`card_border_radius`](General-Settings#option-card_border_radius) | General Settings | [Card](General-Settings#card) | string/number | `null` |
| [`card_border_width`](General-Settings#option-card_border_width) | General Settings | [Card](General-Settings#card) | string/number | `null` |
| [`card_header`](General-Settings#option-card_header) | General Settings | [Card](General-Settings#card) | string | `""` |
| [`card_header_color`](General-Settings#option-card_header_color) | General Settings | [Card](General-Settings#card) | color | `null` |
| [`card_header_letter_spacing`](General-Settings#option-card_header_letter_spacing) | General Settings | [Card](General-Settings#card) | string/number | `null` |
| [`card_header_size`](General-Settings#option-card_header_size) | General Settings | [Card](General-Settings#card) | string | `null` |
| [`card_header_weight`](General-Settings#option-card_header_weight) | General Settings | [Card](General-Settings#card) | string/number | `null` |
| [`card_icon`](General-Settings#option-card_icon) | General Settings | [Card](General-Settings#card) | string | `null` |
| [`card_icon_color`](General-Settings#option-card_icon_color) | General Settings | [Card](General-Settings#card) | string | `null` |
| [`card_icon_image`](General-Settings#option-card_icon_image) | General Settings | [Card](General-Settings#card) | string | `null` |
| [`card_icon_position`](General-Settings#option-card_icon_position) | General Settings | [Card](General-Settings#card) | string | `"left"` |
| [`card_icon_size`](General-Settings#option-card_icon_size) | General Settings | [Card](General-Settings#card) | string | `null` |
| [`card_padding`](General-Settings#option-card_padding) | General Settings | [Card](General-Settings#card) | string/number | `null` |
| [`card_shadow`](General-Settings#option-card_shadow) | General Settings | [Card](General-Settings#card) | boolean | `true` |
| [`carry_forward_ms`](Entity-Settings#option-carry_forward_ms) | Entity | [Graph](Entity-Settings#graph) | number | `null` |
| [`change_ignore_zero`](Entity-Settings#option-change_ignore_zero) | Entity | [Basic](Entity-Settings#basic) | boolean | `false` |
| [`chart_align`](General-Settings#option-chart_align) | General Settings | [Card](General-Settings#card) | string | `"center"` |
| [`chart_mode`](General-Settings#option-chart_mode) | General Settings | [Chart](General-Settings#chart) | string | `"timeline"` |
| [`color`](Entity-Settings#option-color) | Entity | [Colors](Entity-Settings#colors) | string | automatic |
| [`color_thresholds`](Entity-Settings#option-color_thresholds) | Entity | [Colors](Entity-Settings#colors) | object | `null` |
| [`compare`](Entity-Settings#option-compare) | Entity | [Graph](Entity-Settings#graph) | string/number/object/list | `null` |
| [`crosshair`](General-Settings#option-crosshair) *(v4.03)* | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`crosshair_delta`](General-Settings#option-crosshair_delta) *(v4.03)* | General Settings | [Overlay](General-Settings#overlay) | boolean | `true` |
| [`crosshair_legend`](General-Settings#option-crosshair_legend) *(v4.03)* | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`crosshair_pins`](General-Settings#option-crosshair_pins) *(v4.03)* | General Settings | [Overlay](General-Settings#overlay) | number | `1` |
| [`csv_decimal`](General-Settings#option-csv_decimal) *(v2026.12.1)* | General Settings | [Chart](General-Settings#chart) | string | `"."` |
| [`csv_delimiter`](General-Settings#option-csv_delimiter) *(v2026.12.1)* | General Settings | [Chart](General-Settings#chart) | string | `","` |

## D

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`damp_reset_boundary`](Entity-Settings#option-damp_reset_boundary) | Entity | [Basic](Entity-Settings#basic) | boolean | `true` |
| [`data_attribute`](Entity-Settings#option-data_attribute) | Entity | [Advanced](Entity-Settings#advanced) | string | `null` |
| [`data_labels_font_size`](Entity-Settings#option-data_labels_font_size) | Entity | [Graph](Entity-Settings#graph) | number | `null` |
| [`data_source`](Entity-Settings#option-data_source) | Entity | [General](Entity-Settings#general) | string | `null` |
| [`data_source`](General-Settings#option-data_source) | General Settings | [Chart](General-Settings#chart) | string | `"auto"` |
| [`data_time_field`](Entity-Settings#option-data_time_field) | Entity | [Advanced](Entity-Settings#advanced) | string | `"start_time"` |
| [`data_time_unit`](Entity-Settings#option-data_time_unit) | Entity | [Advanced](Entity-Settings#advanced) | string | `"iso"` |
| [`data_time_year`](Entity-Settings#option-data_time_year) | Entity | [Advanced](Entity-Settings#advanced) | number | `null` |
| [`drill_down`](General-Settings#option-drill_down) | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`data_value_expression`](Entity-Settings#option-data_value_expression) | Entity | [Advanced](Entity-Settings#advanced) | string | `null` |
| [`data_value_field`](Entity-Settings#option-data_value_field) | Entity | [Advanced](Entity-Settings#advanced) | string | `"price_per_kwh"` |
| [`data_vars`](Entity-Settings#option-data_vars) | Entity | [Advanced](Entity-Settings#advanced) | map | `null` |
| [`date_picker_default_mode`](General-Settings#option-date_picker_default_mode) | General Settings | [Calendar](General-Settings#calendar) | string | `null` |
| [`date_picker_group`](General-Settings#option-date_picker_group) | General Settings | [Calendar](General-Settings#calendar) | string | `null` |
| [`date_picker_modes`](General-Settings#option-date_picker_modes) | General Settings | [Calendar](General-Settings#calendar) | list | `null` |
| [`date_picker_nav_position`](General-Settings#option-date_picker_nav_position) | General Settings | [Calendar](General-Settings#calendar) | string | `"left"` |
| [`date_picker_position`](General-Settings#option-date_picker_position) | General Settings | [Calendar](General-Settings#calendar) | string | `top` |
| [`date_picker_reset`](General-Settings#option-date_picker_reset) *(v4.03)* | General Settings | [Calendar](General-Settings#calendar) | boolean | `false` |
| [`date_picker_shortcuts_position`](General-Settings#option-date_picker_shortcuts_position) | General Settings | [Calendar](General-Settings#calendar) | string | `"right"` |
| [`date_picker_step`](General-Settings#option-date_picker_step) | General Settings | [Calendar](General-Settings#calendar) | number | `1` |
| [`datetime_format`](General-Settings#option-datetime_format) | General Settings | [X Axis](General-Settings#x-axis) | string | `"system"` |
| [`debug_fetch`](General-Settings#option-debug_fetch) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`decimals`](Entity-Settings#option-decimals) | Entity | [Basic](Entity-Settings#basic) | number | `1` |
| [`default_interval`](General-Settings#option-default_interval) *(v4.04)* | General Settings | [Overlay](General-Settings#overlay) | string | `null` |
| [`duration_unit`](General-Settings#option-duration_unit) | General Settings | [Y Axis](General-Settings#y-axis) | string | `"s"` |

## E

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`enabled`](Entity-Settings#option-enabled) | Entity | [General](Entity-Settings#general) | boolean / string *(v4.05)* | `true` |
| [`energy_collection_key`](General-Settings#option-energy_collection_key) | General Settings | [Calendar](General-Settings#calendar) | string | `null` |
| [`energy_date_sync`](General-Settings#option-energy_date_sync) | General Settings | [Calendar](General-Settings#calendar) | boolean | `false` |
| [`entity`](Entity-Settings#option-entity) | Entity | [General](Entity-Settings#general) | string | **required** |
| [`extended_window_multiplier`](General-Settings#option-extended_window_multiplier) | General Settings | [Chart](General-Settings#chart) | number | `null` |
| [`extrema_bg_color`](Entity-Settings#option-extrema_bg_color) | Entity | [Graph](Entity-Settings#graph) | string | `null` |
| [`extrema_bg_opacity`](Entity-Settings#option-extrema_bg_opacity) | Entity | [Graph](Entity-Settings#graph) | number | `1` |
| [`extrema_color`](Entity-Settings#option-extrema_color) | Entity | [Graph](Entity-Settings#graph) | string | `null` |
| [`extrema_font_size`](Entity-Settings#option-extrema_font_size) | Entity | [Graph](Entity-Settings#graph) | number | `13` |
| [`extrema_show_timestamp`](Entity-Settings#option-extrema_show_timestamp) | Entity | [Graph](Entity-Settings#graph) | boolean | `true` |

## F

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`fill_opacity`](Entity-Settings#option-fill_opacity) | Entity | [Colors](Entity-Settings#colors) | number | `0.4`, bars `0.85` |
| [`fixed_value`](Entity-Settings#option-fixed_value) | Entity | [Advanced](Entity-Settings#advanced) | boolean | `false` |
| [`forecast_horizon`](Entity-Settings#option-forecast_horizon) | Entity | [Advanced](Entity-Settings#advanced) | number | `null` |
| [`fullscreen_button`](General-Settings#option-fullscreen_button) *(v2026.12.1)* | General Settings | [Chart](General-Settings#chart) | boolean | `false` |

## G

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`gauge_columns`](General-Settings#option-gauge_columns) | General Settings | [Chart](General-Settings#chart) | number | `null` |
| [`gauge_show_minmax`](General-Settings#option-gauge_show_minmax) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`gauge_span`](General-Settings#option-gauge_span) | General Settings | [Chart](General-Settings#chart) | number | `270` |
| [`gauge_value_position`](General-Settings#option-gauge_value_position) | General Settings | [Chart](General-Settings#chart) | string | `"below"` |
| [`gauge_value_size`](General-Settings#option-gauge_value_size) | General Settings | [Chart](General-Settings#chart) | number | `null` |
| [`gradient`](Entity-Settings#option-gradient) | Entity | [Colors](Entity-Settings#colors) | boolean | `true` |
| [`graph_end_hour`](General-Settings#option-graph_end_hour) | General Settings | [Calendar](General-Settings#calendar) | number / entity | `null` |
| [`graph_group`](Entity-Settings#option-graph_group) *(v4.08)* | Entity | [Graph](Entity-Settings#graph) | string | `null` |
| [`graph_span`](General-Settings#option-graph_span) *(v2026.12.3)* | General Settings | [Calendar](General-Settings#calendar) | string | `null` |
| [`graph_start`](General-Settings#option-graph_start) | General Settings | [Calendar](General-Settings#calendar) | string | `null` |
| [`graph_start_hour`](General-Settings#option-graph_start_hour) | General Settings | [Calendar](General-Settings#calendar) | number / entity | `null` |
| [`graph_type`](Entity-Settings#option-graph_type) | Entity | [Graph](Entity-Settings#graph) | string | `"line"` |
| [`group_by`](General-Settings#option-group_by) | General Settings | [Chart](General-Settings#chart) | string | `"interval"` |
| [`group_by`](Entity-Settings#option-group_by) *(v4.05)* | Entity | [Basic](Entity-Settings#basic) | string | `null` |
| [`group_by_picker_group`](General-Settings#option-group_by_picker_group) | General Settings | [Overlay](General-Settings#overlay) | string | `null` |
| [`group_by_picker_position`](General-Settings#option-group_by_picker_position) | General Settings | [Overlay](General-Settings#overlay) | string | `"left"` |

## H

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`height`](General-Settings#option-height) | General Settings | [Card](General-Settings#card) | number / `auto` | `150` |
| [`hide_name`](Entity-Settings#option-hide_name) | Entity | [State Row](Entity-Settings#state-row) | boolean | `false` |
| [`hide_on_tooltip`](Entity-Settings#option-hide_on_tooltip) *(v2026.12.1)* | Entity | [Graph](Entity-Settings#graph) | boolean | `false` |
| [`histogram_bins`](General-Settings#option-histogram_bins) | General Settings | [Chart](General-Settings#chart) | number | auto |
| [`hours_to_show`](General-Settings#option-hours_to_show) | General Settings | [Chart](General-Settings#chart) | number | `24` |

## I

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`icon`](Entity-Settings#option-icon) | Entity | [General](Entity-Settings#general) | string | `null` |
| [`icon_color`](Entity-Settings#option-icon_color) | Entity | [Colors](Entity-Settings#colors) | string | `null` |
| [`icon_size`](Entity-Settings#option-icon_size) | Entity | [State Row](Entity-Settings#state-row) | string | `null` |
| [`include_area_names`](General-Settings#option-include_area_names) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`include_attribute_name`](General-Settings#option-include_attribute_name) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`interval_options`](General-Settings#option-interval_options) | General Settings | [Overlay](General-Settings#overlay) | list | `null` |
| [`interval_picker_group`](General-Settings#option-interval_picker_group) | General Settings | [Overlay](General-Settings#overlay) | string | `null` |
| [`interval_picker_position`](General-Settings#option-interval_picker_position) | General Settings | [Overlay](General-Settings#overlay) | string | `"left"` |
| [`invert`](Entity-Settings#option-invert) | Entity | [Advanced](Entity-Settings#advanced) | boolean | `false` |

## L

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`language`](General-Settings#option-language) | General Settings | [X Axis](General-Settings#x-axis) | string | `"auto"` |
| [`legend_click_mode`](General-Settings#option-legend_click_mode) *(v2026.12.1)* | General Settings | [Chart](General-Settings#chart) | number | `1` |
| [`legend_position`](General-Settings#option-legend_position) | General Settings | [Chart](General-Settings#chart) | string | `"center"` |
| [`legend_stats`](Entity-Settings#option-legend_stats) | Entity | [State Row](Entity-Settings#state-row) | list | `["min","avg","max"]` |
| [`line_style`](Entity-Settings#option-line_style) | Entity | [Graph](Entity-Settings#graph) | string | `solid` |
| [`line_width`](Entity-Settings#option-line_width) | Entity | [Graph](Entity-Settings#graph) | number | `2.5` |
| [`logarithmic`](General-Settings#option-logarithmic) | General Settings | [Y Axis](General-Settings#y-axis) | boolean | `false` |
| [`lower_bound`](Entity-Settings#option-lower_bound) | Entity | [Graph](Entity-Settings#graph) | string/number | `null` |
| [`lower_bound`](General-Settings#option-lower_bound) | General Settings | [Y Axis](General-Settings#y-axis) | string/number | `null` |
| [`lower_bound_secondary`](General-Settings#option-lower_bound_secondary) | General Settings | [Y Axis](General-Settings#y-axis) | string/number | `null` |

## M

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`max_visible_interval`](General-Settings#option-max_visible_interval) | General Settings | [Chart](General-Settings#chart) | number | `null` |
| [`min_bound_range`](General-Settings#option-min_bound_range) | General Settings | [Y Axis](General-Settings#y-axis) | string/number | `null` |
| [`min_bound_range_secondary`](General-Settings#option-min_bound_range_secondary) | General Settings | [Y Axis](General-Settings#y-axis) | string/number | `null` |
| [`moving_averages`](Entity-Settings#option-moving_averages) | Entity | [Graph](Entity-Settings#graph) | list | `null` |

## N

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`name`](Entity-Settings#option-name) | Entity | [General](Entity-Settings#general) | string | `null` |
| [`name_position`](Entity-Settings#option-name_position) | Entity | [State Row](Entity-Settings#state-row) | string | `null` |
| [`name_size`](Entity-Settings#option-name_size) | Entity | [State Row](Entity-Settings#state-row) | string | `null` |
| [`needle_color`](Entity-Settings#option-needle_color) | Entity | [Colors](Entity-Settings#colors) | string | `null` |
| [`now_line_color`](General-Settings#option-now_line_color) | General Settings | [X Axis](General-Settings#x-axis) | string | `null` |
| [`now_line_opacity`](General-Settings#option-now_line_opacity) | General Settings | [X Axis](General-Settings#x-axis) | number | `null` |
| [`now_line_style`](General-Settings#option-now_line_style) | General Settings | [X Axis](General-Settings#x-axis) | string | `null` |
| [`now_line_width`](General-Settings#option-now_line_width) | General Settings | [X Axis](General-Settings#x-axis) | number | `null` |
| [`number_format`](Entity-Settings#option-number_format) | Entity | [Basic](Entity-Settings#basic) | string | `"system"` |

## O

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`offset`](Entity-Settings#option-offset) | Entity | [Advanced](Entity-Settings#advanced) | string/number | `0` |

## P

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`period_bars`](General-Settings#option-period_bars) *(v2026.12.3)* | General Settings | [Chart](General-Settings#chart) | boolean | `true` |
| [`period_highlight`](General-Settings#option-period_highlight) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`period_highlight_color`](General-Settings#option-period_highlight_color) | General Settings | [Chart](General-Settings#chart) | string | `null` |
| [`pie_3d`](General-Settings#option-pie_3d) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`pie_center_color`](General-Settings#option-pie_center_color) | General Settings | [Chart](General-Settings#chart) | string | `null` |
| [`pie_center_font_size`](General-Settings#option-pie_center_font_size) | General Settings | [Chart](General-Settings#chart) | number | `null` |
| [`pie_label_color`](General-Settings#option-pie_label_color) | General Settings | [Chart](General-Settings#chart) | string | `null` |
| [`pie_label_font_size`](General-Settings#option-pie_label_font_size) | General Settings | [Chart](General-Settings#chart) | number | `null` |
| [`pie_label_format`](General-Settings#option-pie_label_format) | General Settings | [Chart](General-Settings#chart) | string | `"value"` |
| [`pie_label_outside_color`](General-Settings#option-pie_label_outside_color) *(v4.07)* | General Settings | [Chart](General-Settings#chart) | string | `null` |
| [`pie_spacing`](General-Settings#option-pie_spacing) | General Settings | [Chart](General-Settings#chart) | number | `0` |
| [`pie_style`](General-Settings#option-pie_style) | General Settings | [Chart](General-Settings#chart) | string | `"donut"` |
| [`point_colors`](Entity-Settings#option-point_colors) | Entity | [Colors](Entity-Settings#colors) | string | `null` |
| [`point_size`](Entity-Settings#option-point_size) | Entity | [Graph](Entity-Settings#graph) | number | auto |
| [`points_per_hour`](Entity-Settings#option-points_per_hour) | Entity | [Basic](Entity-Settings#basic) | number | `null` |
| [`points_per_hour`](General-Settings#option-points_per_hour) | General Settings | [Chart](General-Settings#chart) | number | `2` |
| [`pph_picker_group`](General-Settings#option-pph_picker_group) | General Settings | [Overlay](General-Settings#overlay) | string | `null` |
| [`pph_picker_position`](General-Settings#option-pph_picker_position) | General Settings | [Overlay](General-Settings#overlay) | string | `"left"` |
| [`price_attribute`](Entity-Settings#option-price_attribute) | Entity | [Advanced](Entity-Settings#advanced) | string | `null` |
| [`price_entity`](Entity-Settings#option-price_entity) | Entity | [Advanced](Entity-Settings#advanced) | string | `null` |
| [`primary_state_as`](Entity-Settings#option-primary_state_as) | Entity | [State Row](Entity-Settings#state-row) | string | `null` |

## R

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`ranking_min_value`](General-Settings#option-ranking_min_value) | General Settings | [Chart](General-Settings#chart) | number | `null` |
| [`ranking_max_value`](General-Settings#option-ranking_max_value) *(v4.05)* | General Settings | [Chart](General-Settings#chart) | number | `null` |
| [`ranking_order`](General-Settings#option-ranking_order) *(v4.09)* | General Settings | [Chart](General-Settings#chart) | string | `"value"` |
| [`ref_attribute`](Entity-Settings#option-ref_attribute) | Entity | [Advanced](Entity-Settings#advanced) | string | `null` |
| [`ref_entity`](Entity-Settings#option-ref_entity) | Entity | [Advanced](Entity-Settings#advanced) | string | `null` |
| [`ref_op`](Entity-Settings#option-ref_op) | Entity | [Advanced](Entity-Settings#advanced) | string | `"subtract"` |
| [`rise_fall_colors`](Entity-Settings#option-rise_fall_colors) | Entity | [Colors](Entity-Settings#colors) | object | `null` |

## S

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`scatter_trend_line`](General-Settings#option-scatter_trend_line) | General Settings | [Chart](General-Settings#chart) | boolean | `true` |
| [`scroll_mode`](General-Settings#option-scroll_mode) | General Settings | [Chart](General-Settings#chart) | string | `"scrollbar"` |
| [`scroll_sync`](General-Settings#option-scroll_sync) | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`scroll_sync_group`](General-Settings#option-scroll_sync_group) | General Settings | [Overlay](General-Settings#overlay) | string | `null` |
| [`share_state`](Entity-Settings#option-share_state) *(v4.08)* | Entity | [Advanced](Entity-Settings#advanced) | string | `null` |
| [`show_attribute_list`](General-Settings#option-show_attribute_list) | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`show_average`](Entity-Settings#option-show_average) | Entity | [Graph](Entity-Settings#graph) | boolean | `false` |
| [`show_color_dot`](Entity-Settings#option-show_color_dot) | Entity | [State Row](Entity-Settings#state-row) | boolean | `true` |
| [`show_data_labels`](Entity-Settings#option-show_data_labels) | Entity | [Graph](Entity-Settings#graph) | boolean | `false` |
| [`show_date_picker`](General-Settings#option-show_date_picker) | General Settings | [Calendar](General-Settings#calendar) | boolean | `false` |
| [`show_export`](General-Settings#option-show_export) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`show_extrema`](Entity-Settings#option-show_extrema) | Entity | [Graph](Entity-Settings#graph) | string | `"click"` |
| [`show_extrema_max`](Entity-Settings#option-show_extrema_max) | Entity | [Graph](Entity-Settings#graph) | boolean | `true` |
| [`show_extrema_min`](Entity-Settings#option-show_extrema_min) | Entity | [Graph](Entity-Settings#graph) | boolean | `true` |
| [`show_fill`](Entity-Settings#option-show_fill) | Entity | [Graph](Entity-Settings#graph) | boolean | `true` |
| [`show_full_period`](General-Settings#option-show_full_period) | General Settings | [Calendar](General-Settings#calendar) | boolean | `false` |
| [`show_graph`](Entity-Settings#option-show_graph) | Entity | [Graph](Entity-Settings#graph) | boolean | `true` |
| [`show_cell_values`](General-Settings#option-show_cell_values) | General Settings | [Chart](General-Settings#chart) | boolean | `true` |
| [`show_grid`](General-Settings#option-show_grid) | General Settings | [Chart](General-Settings#chart) | boolean | `true` |
| [`show_group_by_picker`](General-Settings#option-show_group_by_picker) | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`show_in_compact_legend`](Entity-Settings#option-show_in_compact_legend) *(v4.07)* | Entity | [Graph](Entity-Settings#graph) | boolean | `true` |
| [`show_in_legend`](Entity-Settings#option-show_in_legend) | Entity | [State Row](Entity-Settings#state-row) | boolean | `false` |
| [`show_interval_picker`](General-Settings#option-show_interval_picker) | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`show_legend`](General-Settings#option-show_legend) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`show_line`](Entity-Settings#option-show_line) | Entity | [Graph](Entity-Settings#graph) | boolean | `true` |
| [`show_now_line`](General-Settings#option-show_now_line) | General Settings | [X Axis](General-Settings#x-axis) | boolean | `true` |
| [`show_points`](Entity-Settings#option-show_points) | Entity | [Graph](Entity-Settings#graph) | boolean | `false` |
| [`show_pph_picker`](General-Settings#option-show_pph_picker) | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`show_range_band`](Entity-Settings#option-show_range_band) | Entity | [Graph](Entity-Settings#graph) | boolean | `false` |
| [`show_range_values`](Entity-Settings#option-show_range_values) | Entity | [State Row](Entity-Settings#state-row) | boolean | `false` |
| [`show_second_state_as`](Entity-Settings#option-show_second_state_as) | Entity | [State Row](Entity-Settings#state-row) | string | `null` |
| [`show_state`](Entity-Settings#option-show_state) | Entity | [State Row](Entity-Settings#state-row) | boolean | `true` |
| [`show_state_last`](Entity-Settings#option-show_state_last) | Entity | [State Row](Entity-Settings#state-row) | boolean | `false` |
| [`show_timestamp`](Entity-Settings#option-show_timestamp) | Entity | [State Row](Entity-Settings#state-row) | boolean | `false` |
| [`show_tooltip`](General-Settings#option-show_tooltip) | General Settings | [Overlay](General-Settings#overlay) | boolean | `true` |
| [`show_tooltip_total`](General-Settings#option-show_tooltip_total) | General Settings | [Overlay](General-Settings#overlay) | boolean | `true` |
| [`show_trend_icon`](Entity-Settings#option-show_trend_icon) | Entity | [State Row](Entity-Settings#state-row) | boolean | `true` |
| [`show_x_axis`](General-Settings#option-show_x_axis) | General Settings | [X Axis](General-Settings#x-axis) | boolean | `true` |
| [`show_x_ticks`](General-Settings#option-show_x_ticks) | General Settings | [X Axis](General-Settings#x-axis) | boolean | `false` |
| [`show_y_axis`](General-Settings#option-show_y_axis) | General Settings | [Y Axis](General-Settings#y-axis) | boolean | `true` |
| [`show_y_axis_label`](General-Settings#option-show_y_axis_label) | General Settings | [Y Axis](General-Settings#y-axis) | boolean | `false` |
| [`show_y_ticks`](General-Settings#option-show_y_ticks) | General Settings | [Y Axis](General-Settings#y-axis) | boolean | `false` |
| [`show_y2_axis`](General-Settings#option-show_y2_axis) | General Settings | [Y Axis](General-Settings#y-axis) | boolean | `false` |
| [`show_zoom_buttons`](General-Settings#option-show_zoom_buttons) *(v4.04)* | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`smooth`](Entity-Settings#option-smooth) | Entity | [Graph](Entity-Settings#graph) | boolean | `true` |
| [`solar_forecast`](Entity-Settings#option-solar_forecast) *(v4.07)* | Entity | [Advanced](Entity-Settings#advanced) | boolean | `false` |
| [`solar_forecast_source`](Entity-Settings#option-solar_forecast_source) *(v4.07)* | Entity | [Advanced](Entity-Settings#advanced) | string | `null` |
| [`sparkline`](General-Settings#option-sparkline) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`stack_group`](Entity-Settings#option-stack_group) | Entity | [Graph](Entity-Settings#graph) | string | `null` |
| [`stacked`](General-Settings#option-stacked) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`stacked`](Entity-Settings#option-stacked) *(v4.07)* | Entity | [Graph](Entity-Settings#graph) | boolean | `null` (inherit) |
| [`state_adaptive_color`](Entity-Settings#option-state_adaptive_color) | Entity | [Colors](Entity-Settings#colors) | boolean | `false` |
| [`state_color`](Entity-Settings#option-state_color) | Entity | [Colors](Entity-Settings#colors) | string | `null` |
| [`state_layout`](General-Settings#option-state_layout) | General Settings | [Card](General-Settings#card) | string | `"default"` |
| [`state_map`](Entity-Settings#option-state_map) | Entity | [Advanced](Entity-Settings#advanced) | list | `null` |
| [`state_size`](Entity-Settings#option-state_size) | Entity | [State Row](Entity-Settings#state-row) | string | `null` |
| [`state_strip_height`](General-Settings#option-state_strip_height) *(v4.03)* | General Settings | [Chart](General-Settings#chart) | number | `16` |
| [`state_strip_labels`](General-Settings#option-state_strip_labels) *(v4.03)* | General Settings | [Chart](General-Settings#chart) | boolean | `true` |
| [`state_strip_title_font_size`](General-Settings#option-state_strip_title_font_size) *(v4.05)* | General Settings | [Chart](General-Settings#chart) | number | `null` |
| [`state_strip_title_position`](General-Settings#option-state_strip_title_position) *(v4.05)* | General Settings | [Chart](General-Settings#chart) | string | `"above"` |
| [`state_strip_titles`](General-Settings#option-state_strip_titles) *(v4.05)* | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`state_timeline_bucket`](General-Settings#option-state_timeline_bucket) *(v4.08)* | General Settings | [Chart](General-Settings#chart) | string | `null` |
| [`state_timeline_corner_radius`](General-Settings#option-state_timeline_corner_radius) | General Settings | [Chart](General-Settings#chart) | number | `3` |
| [`state_timeline_label_font_size`](General-Settings#option-state_timeline_label_font_size) | General Settings | [Chart](General-Settings#chart) | number | `10` / `11` |
| [`state_timeline_row_height`](General-Settings#option-state_timeline_row_height) *(v4.05)* | General Settings | [Chart](General-Settings#chart) | number | `null` |
| [`state_timeline_show_labels`](General-Settings#option-state_timeline_show_labels) | General Settings | [Chart](General-Settings#chart) | boolean | `true` |
| [`state_timeline_show_share`](General-Settings#option-state_timeline_show_share) *(v4.08)* | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`statistic_id`](Entity-Settings#option-statistic_id) | Entity | [General](Entity-Settings#general) | string | `null` |
| [`styles`](General-Settings#option-styles) *(v4.05)* | General Settings | [Card](General-Settings#card) | string | `null` |
| [`sync_group`](General-Settings#option-sync_group) *(v4.03)* | General Settings | [Calendar](General-Settings#calendar) | string | `null` |

## T

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`tap_action`](Entity-Settings#option-tap_action) | Entity | [General](Entity-Settings#general) | object | `null` |
| [`time_zone`](General-Settings#option-time_zone) | General Settings | [X Axis](General-Settings#x-axis) | string | `"auto"` |
| [`tooltip_match_axis`](General-Settings#option-tooltip_match_axis) | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`tooltip_name`](Entity-Settings#option-tooltip_name) | Entity | [General](Entity-Settings#general) | string | `null` |
| [`tooltip_order`](General-Settings#option-tooltip_order) | General Settings | [Overlay](General-Settings#overlay) | string | `"default"` |
| [`tooltip_stacked_total`](General-Settings#option-tooltip_stacked_total) | General Settings | [Overlay](General-Settings#overlay) | boolean | `true` |
| [`tooltip_sync`](General-Settings#option-tooltip_sync) | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`tooltip_sync_group`](General-Settings#option-tooltip_sync_group) | General Settings | [Overlay](General-Settings#overlay) | string | `null` |
| [`trend_down_color`](Entity-Settings#option-trend_down_color) | Entity | [State Row](Entity-Settings#state-row) | string | `null` |
| [`trend_icon_size`](Entity-Settings#option-trend_icon_size) | Entity | [State Row](Entity-Settings#state-row) | string | `null` |
| [`trend_period_hours`](Entity-Settings#option-trend_period_hours) | Entity | [State Row](Entity-Settings#state-row) | number | `1` |
| [`trend_stable_color`](Entity-Settings#option-trend_stable_color) | Entity | [State Row](Entity-Settings#state-row) | string | `null` |
| [`trend_up_color`](Entity-Settings#option-trend_up_color) | Entity | [State Row](Entity-Settings#state-row) | string | `null` |

## U

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`unit`](Entity-Settings#option-unit) | Entity | [General](Entity-Settings#general) | string | `null` |
| [`update_interval`](General-Settings#option-update_interval) | General Settings | [Chart](General-Settings#chart) | number | `null` |
| [`upper_bound`](Entity-Settings#option-upper_bound) | Entity | [Graph](Entity-Settings#graph) | string/number | `null` |
| [`upper_bound`](General-Settings#option-upper_bound) | General Settings | [Y Axis](General-Settings#y-axis) | string/number | `null` |
| [`upper_bound_secondary`](General-Settings#option-upper_bound_secondary) | General Settings | [Y Axis](General-Settings#y-axis) | string/number | `null` |
| [`use_only_area_name`](General-Settings#option-use_only_area_name) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |
| [`use_only_attribute_name`](General-Settings#option-use_only_attribute_name) | General Settings | [Chart](General-Settings#chart) | boolean | `false` |

## V

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`value_factor`](Entity-Settings#option-value_factor) | Entity | [Advanced](Entity-Settings#advanced) | number | `0` |
| [`value_transform`](Entity-Settings#option-value_transform) | Entity | [Advanced](Entity-Settings#advanced) | string | `null` |

## W

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`waterfall_total`](General-Settings#option-waterfall_total) | General Settings | [Chart](General-Settings#chart) | boolean | `true` |

## X

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`x_axis_color`](General-Settings#option-x_axis_color) | General Settings | [X Axis](General-Settings#x-axis) | string | `null` |
| [`x_axis_date_color`](General-Settings#option-x_axis_date_color) | General Settings | [X Axis](General-Settings#x-axis) | string | `null` |
| [`x_axis_font_opacity`](General-Settings#option-x_axis_font_opacity) | General Settings | [X Axis](General-Settings#x-axis) | number | `null` |
| [`x_axis_datetime_format`](General-Settings#option-x_axis_datetime_format) | General Settings | [X Axis](General-Settings#x-axis) | string | `null` |
| [`x_axis_font_size`](General-Settings#option-x_axis_font_size) | General Settings | [X Axis](General-Settings#x-axis) | number | `null` |
| [`x_axis_interval`](General-Settings#option-x_axis_interval) | General Settings | [X Axis](General-Settings#x-axis) | string | `null` |
| [`x_grid_color`](General-Settings#option-x_grid_color) | General Settings | [X Axis](General-Settings#x-axis) | string | `null` |
| [`x_grid_opacity`](General-Settings#option-x_grid_opacity) | General Settings | [X Axis](General-Settings#x-axis) | number | `0.15` |
| [`x_grid_style`](General-Settings#option-x_grid_style) | General Settings | [X Axis](General-Settings#x-axis) | string | `"dashed"` |
| [`x_grid_width`](General-Settings#option-x_grid_width) | General Settings | [X Axis](General-Settings#x-axis) | number | `1` |

## Y

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`y_axis`](Entity-Settings#option-y_axis) | Entity | [Basic](Entity-Settings#basic) | string | `"primary"` |
| [`y_axis_color`](General-Settings#option-y_axis_color) | General Settings | [Y Axis](General-Settings#y-axis) | string | `null` |
| [`y_axis_decimals`](General-Settings#option-y_axis_decimals) | General Settings | [Y Axis](General-Settings#y-axis) | number | `null` |
| [`y_axis_font_opacity`](General-Settings#option-y_axis_font_opacity) | General Settings | [Y Axis](General-Settings#y-axis) | number | `null` |
| [`y_axis_font_size`](General-Settings#option-y_axis_font_size) | General Settings | [Y Axis](General-Settings#y-axis) | number | `null` |
| [`y_axis_format`](General-Settings#option-y_axis_format) | General Settings | [Y Axis](General-Settings#y-axis) | string | `null` |
| [`y_axis_label`](General-Settings#option-y_axis_label) | General Settings | [Y Axis](General-Settings#y-axis) | string | `null` |
| [`y_axis_number_format`](General-Settings#option-y_axis_number_format) | General Settings | [Y Axis](General-Settings#y-axis) | string | `"system"` |
| [`y_axis_round_ticks`](General-Settings#option-y_axis_round_ticks) | General Settings | [Y Axis](General-Settings#y-axis) | boolean | `true` |
| [`y_axis_ticks`](General-Settings#option-y_axis_ticks) | General Settings | [Y Axis](General-Settings#y-axis) | number | `4` |
| [`y_grid_color`](General-Settings#option-y_grid_color) | General Settings | [Y Axis](General-Settings#y-axis) | string | `null` |
| [`y_grid_opacity`](General-Settings#option-y_grid_opacity) | General Settings | [Y Axis](General-Settings#y-axis) | number | `0.15` |
| [`y_grid_style`](General-Settings#option-y_grid_style) | General Settings | [Y Axis](General-Settings#y-axis) | string | `"dashed"` |
| [`y_grid_width`](General-Settings#option-y_grid_width) | General Settings | [Y Axis](General-Settings#y-axis) | number | `1` |
| [`y2_axis_format`](General-Settings#option-y2_axis_format) | General Settings | [Y Axis](General-Settings#y-axis) | string | `null` |
| [`y2_axis_label`](General-Settings#option-y2_axis_label) | General Settings | [Y Axis](General-Settings#y-axis) | string | `null` |
| [`y2_axis_ticks`](General-Settings#option-y2_axis_ticks) | General Settings | [Y Axis](General-Settings#y-axis) | number | `null` |
| [`year_start_day`](General-Settings#option-year_start_day) *(v2026.12.1)* | General Settings | [Calendar](General-Settings#calendar) | number | `null` |
| [`year_start_month`](General-Settings#option-year_start_month) *(v4.05)* | General Settings | [Calendar](General-Settings#calendar) | number | `null` |

## Z

| Option | Scope | Section | Type | Default |
|---|---|---|---|---|
| [`z_index`](Entity-Settings#option-z_index) | Entity | [Graph](Entity-Settings#graph) | number | `0` |
| [`zoom_sync`](General-Settings#option-zoom_sync) | General Settings | [Overlay](General-Settings#overlay) | boolean | `false` |
| [`zoom_sync_group`](General-Settings#option-zoom_sync_group) | General Settings | [Overlay](General-Settings#overlay) | string | `null` |

## New in v4.05

New options (each also sits in its alphabetical table above): [`state_timeline_row_height`](General-Settings#option-state_timeline_row_height) (see [State Timeline](Chart-Modes#state-timeline)), [`ranking_max_value`](General-Settings#option-ranking_max_value) (see [Ranking](Chart-Modes#ranking)), [`year_start_month`](General-Settings#option-year_start_month) (see [Year starting in another month](Time-History-and-Comparison#year-starting-in-another-month-v405)), [`styles`](General-Settings#option-styles) (see [CSS Styling](CSS-Styling#without-card-mod-the-styles-option-v405)), [`state_strip_titles`](General-Settings#option-state_strip_titles), [`state_strip_title_font_size`](General-Settings#option-state_strip_title_font_size) and [`state_strip_title_position`](General-Settings#option-state_strip_title_position) (see [State Strips](Chart-Modes#state-strips-new-in-v403)), the per-entity [`group_by`](Entity-Settings#option-group_by) (see [Mixing groupings in one chart](Time-History-and-Comparison#mixing-groupings-in-one-chart-v405)).

New values on existing options:

| Option | New value | What it does |
|---|---|---|
| [`enabled`](Entity-Settings#option-enabled) | an entity ID — `input_boolean.x` or `"!input_boolean.x"` | The entity follows the helper live: shown while it is on (or, with `!`, hidden while it is on). Fetched as usual, only shown or hidden, so the flip is instant on every card pointing at the helper; `false` still skips the fetch. See [Hide strips from one helper](Chart-Modes#hide-strips-from-one-helper-v405). |

---

## New in v4.04

New options (each also sits in its alphabetical table above): [`show_zoom_buttons`](General-Settings#option-show_zoom_buttons) (see [Zoom Buttons](Zoom-Export-and-Tools#-brush-zoom)), [`default_interval`](General-Settings#option-default_interval) (see [Interval Picker](Examples#-interval-picker--attribute-switcher)).

New values on existing options:

| Option | New value | What it does |
|---|---|---|
| [`lower_bound`](General-Settings#option-lower_bound) / [`upper_bound`](General-Settings#option-upper_bound) / [`lower_bound_secondary`](General-Settings#option-lower_bound_secondary) / [`upper_bound_secondary`](General-Settings#option-upper_bound_secondary) / [`min_bound_range`](General-Settings#option-min_bound_range) / [`min_bound_range_secondary`](General-Settings#option-min_bound_range_secondary) / per-entity [`lower_bound`](Entity-Settings#option-lower_bound) / [`upper_bound`](Entity-Settings#option-upper_bound) | an entity ID, with or without the soft `~` prefix | The axis edge follows that helper's state live — move an `input_number` or pick an `input_select` preset and every card pointing at it rescales at once, with no refetch. A state that isn't a number hands that edge back to auto-scale. See [Bounds](Reference#-bounds). |
| [`date_picker_modes`](General-Settings#option-date_picker_modes) / [`date_picker_default_mode`](General-Settings#option-date_picker_default_mode) | `last_2y`, `last_3y`, `last_5y` | Rolling windows of 24, 36 and 60 months ending at *now*, shown as the `2Y` / `3Y` / `5Y` buttons after `12M`. The arrows step a whole period at a time. See [Rolling windows](Time-History-and-Comparison#rolling-windows-last-15m--last-5y). |
| [`value_transform`](Entity-Settings#option-value_transform) | the time variables `t`, `now`, `hour`, `weekday` | The expression also receives this point's timestamp, the current time, the hour of day as a decimal and the ISO weekday — enough for a per-entity time filter without a template entity. See [Time variables](Data-Sources-and-Math#time-variables-new-in-v404). |
| [`axis_style`](General-Settings#option-axis_style) | `native` (widened) | `native` now restyles the per-entity legend as well as the axes and grid: names and values take `--primary-text-color` at full strength and the values grow to 12 px. See [`axis_style`](General-Settings#option-axis_style). |

---

## New in v4.03

New options (each also sits in its alphabetical table above): [`bar_corner_radius`](General-Settings#option-bar_corner_radius), [`crosshair`](General-Settings#option-crosshair), [`crosshair_pins`](General-Settings#option-crosshair_pins), [`crosshair_delta`](General-Settings#option-crosshair_delta), [`crosshair_legend`](General-Settings#option-crosshair_legend) (see [Crosshair Pins](Zoom-Export-and-Tools#-crosshair-pins)), [`date_picker_reset`](General-Settings#option-date_picker_reset), [`sync_group`](General-Settings#option-sync_group), [`state_strip_height`](General-Settings#option-state_strip_height), [`state_strip_labels`](General-Settings#option-state_strip_labels).

New values on existing options:

| Option | New value | What it does |
|---|---|---|
| [`graph_type`](Entity-Settings#option-graph_type) | `state_strip` | Draws the entity as a band of coloured states under the X axis instead of as a curve. Row height and in-band labels come from `state_strip_height` / `state_strip_labels`; binary and select-style entities are coloured automatically, or give the entity a `state_map` with a `color:` per state. |
| [`chart_mode`](General-Settings#option-chart_mode) | `controller` | Turns the card into a chart-less one-row card that holds only the date-picker bar and drives every card in its `sync_group`. Also available from the card picker as `type: custom:statistics-graph-chart-controller`. See [Date Picker](Time-History-and-Comparison#controller-card--pickers-without-a-chart-v403). |
| [`date_picker_modes`](General-Settings#option-date_picker_modes) / [`date_picker_default_mode`](General-Settings#option-date_picker_default_mode) | `last_1h`, `last_6h`, `last_12h` | Rolling windows ending at *now*, shown as the `1H` / `6H` / `12H` buttons — they count exact elapsed hours, even across a daylight-saving change. |
| [`annotations`](General-Settings#option-annotations) | `attribute` (per entry) | Entity-driven `event` / `span` entries can match one of the entity's attributes instead of its state; `state` then holds the attribute value (dots reach nested attributes, numbers compare numerically). See [Annotations](Zoom-Export-and-Tools#-annotations). |

---

## Related pages

- [Configuration overview](Configuration)
- [General Settings](General-Settings)
- [Entity Settings](Entity-Settings)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
- [↑ Back to top](#option-index)
