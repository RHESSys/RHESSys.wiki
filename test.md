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