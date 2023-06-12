<p>ParticipantParameter AbbreviationDescription (what does abbreviation stand for?)Relevant explanation/Information (i.e. what it does, why it matters, major affect, etc...)</p>
<table width="729">
<tbody>
<tr>
<td style="width: 33.0469px;">WB</td>
<td style="width: 173.234px;">epc.netpabs_age_mult</td>
<td style="width: 139.188px;">Net fPAR age multiplier</td>
<td style="width: 355.531px;">0 - 1, (percent) multiplier (added to 100%) on the sunlit and shaded netpabs (before used in compute_farq_psn), modifying only the leaf age &lt; 1 year component (leafc_age1).&nbsp;</td>
</tr>
<tr>
<td style="width: 33.0469px;">WB</td>
<td style="width: 173.234px;">epc.netpabs</td>
<td style="width: 139.188px;">Net fPAR effectively absorbed</td>
<td style="width: 355.531px;">If netpabs_sunlit or netpabs_shaded are not provided, they are intialized using netpabs.</td>
</tr>
<tr>
<td style="width: 33.0469px;">WB</td>
<td style="width: 173.234px;">epc.netpabs_sunlit</td>
<td style="width: 139.188px;">Net fPAR effectively absorbed for sunlit&nbsp;</td>
<td style="width: 355.531px;">Modified by leaf age and netpabs_age_mult, then used in compute_farq_psn (separate from shaded)</td>
</tr>
<tr>
<td style="width: 33.0469px;">WB</td>
<td style="width: 173.234px;">epc.netpabs_shaded</td>
<td style="width: 139.188px;">Net fPAR effectively absorbed for shaded</td>
<td style="width: 355.531px;">Modified by leaf age and netpabs_age_mult, then used in compute_farq_psn (separate from sunlit)</td>
</tr>
</tbody>
</table>




<p>ParticipantParameter AbbreviationDescription (what does abbreviation stand for?)Relevant explanation/Information (i.e. what it does, why it matters, major affect, etc...)</p>
<table width="729">
<tbody>
<tr>
<td style="width: 28.0625px;">WB</td>
<td style="width: 160.781px;">epc.netpabs_age_mult</td>
<td style="width: 93.2031px;">Net fPAR age multiplier</td>
<td style="width: 418.953px;">0 - 1, (percent) multiplier (added to 100%) on the sunlit and shaded netpabs (before used in compute_farq_psn), modifying only the leaf age &lt; 1 year component (leafc_age1).&nbsp;</td>
</tr>
<tr>
<td style="width: 28.0625px;">WB</td>
<td style="width: 160.781px;">epc.netpabs</td>
<td style="width: 93.2031px;">Net fPAR effectively absorbed</td>
<td style="width: 418.953px;">If netpabs_sunlit or netpabs_shaded are not provided, they are intialized using netpabs.</td>
</tr>
<tr>
<td style="width: 28.0625px;">WB</td>
<td style="width: 160.781px;">epc.netpabs_sunlit</td>
<td style="width: 93.2031px;">Net fPAR effectively absorbed for sunlit&nbsp;</td>
<td style="width: 418.953px;">Modified by leaf age and netpabs_age_mult, then used in compute_farq_psn (separate from shaded)</td>
</tr>
<tr>
<td style="width: 28.0625px;">WB</td>
<td style="width: 160.781px;">epc.netpabs_shaded</td>
<td style="width: 93.2031px;">Net fPAR effectively absorbed for shaded</td>
<td style="width: 418.953px;">Modified by leaf age and netpabs_age_mult, then used in compute_farq_psn (separate from sunlit)</td>
</tr>
</tbody>
</table>
<table style="width: 549px; height: 935px;" role="table">
<tbody>
<tr>
<td style="width: 158.688px;">epc.allocation_flag</td>
<td style="width: 81.2812px;">Carbon Allocation strategy</td>
<td style="width: 77.2812px;">Constant,<br />Dickenson,<br />Waring,<br />Combined</td>
<td style="width: 51.1875px;" align="right">Waring</td>
<td style="width: 146.562px;">(grasses should be set to combined)</td>
</tr>
<tr>
<td style="width: 158.688px;">epc.<br />storage_transfer_prop</td>
<td style="width: 81.2812px;">Amount of this year's annual allocation to be used</td>
<td style="width: 77.2812px;">range 0-1</td>
<td style="width: 51.1875px;" align="right">0.7</td>
<td style="width: 146.562px;">value &lt; 1.0 will maintain a carbon store for use in bad years</td>
</tr>
<tr>
<td style="width: 158.688px;">epc.cpool_mort_fract</td>
<td style="width: 81.2812px;">NSC pool mortality fraction</td>
<td style="width: 77.2812px;">&nbsp;</td>
<td style="width: 51.1875px;" align="right">0.001</td>
<td style="width: 146.562px;">Fraction of total plant C in NSC pool below which drought stress mortality occurs- can be interpreted as the fraction of the stand biomass that died</td>
</tr>
<tr>
<td style="width: 158.688px;">epc.froot_turnover</td>
<td style="width: 81.2812px;">Annual fine root turnover fraction</td>
<td style="width: 77.2812px;">range 0-1</td>
<td style="width: 51.1875px;" align="right">0.27</td>
<td style="width: 146.562px;">(percent carbon per year)</td>
</tr>
<tr>
<td style="width: 158.688px;">epc.deadleaf_turnover</td>
<td style="width: 81.2812px;">Dead leaf turnover</td>
<td style="width: 77.2812px;">&nbsp;</td>
<td style="width: 51.1875px;" align="right">1.0</td>
<td style="width: 146.562px;">Only used for grasses; Proportion of standing (but dead) grass to move into litter pool; important with grass understory; default value of 1.0 turns off use of deadleaf - value other than 1.0 should be used for grasses</td>
</tr>
</tbody>
</table>