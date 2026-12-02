ERL perspective (GasPay) -- figure files. Each subfolder is self-contained: all inputs are
inside it and all paths are relative. 

FIGURE 1  Sankey: current -> potential fuel mix (2021 CHAP national survey)
  Run:     open fig1_sankey/white_paper_sankey.Rmd in RStudio and Run All (or knit)
  Needs:   R packages networkD3, readxl, dplyr, htmlwidgets (+ webshot2 for the PNG)
  Input:   sankey_wp.xlsx  -- sheets "nodes" (labels, %, colour group) and "links"
           (source -> target). Values from Gill-Wiehl et al. 2026; raw n's in "links_check",
           weighted stove cross-tab in "Sheet2".
  Output:  sankey_fig1.html, sankey_fig1.png


FIGURE 2  Annual charcoal demand, observed districts (n = 168), kilotonnes/year
  Run:     open fig2_charcoal_map/1_21_26_scale_up_method_charcoal.ipynb from inside
           fig2_charcoal_map/ and Run All (cell 1 needs cell 0)
  Needs:   pandas, numpy, matplotlib, seaborn, scipy, geopandas
  Inputs:  census_plus_chap_district_merged_separate.csv
           gha_admin_boundaries.shp/gha_admin2.*  (district shapefile)
  Outputs: cell 0 -> national_estimate_scaled.png, national_estimate_summary.csv
                     (total charcoal 0.557 Mt/yr [0.467, 0.656])
           cell 1 -> ghana_charcoal_demand_observed.png  (= Figure 2)
           cell 2 -> charcoal -> LPG equivalent (0.183 Mt/yr [0.153, 0.215])
           cell 3 -> CO2e (charcoal 2.98, LPG 0.71, net avoided 2.27 MtCO2e)


