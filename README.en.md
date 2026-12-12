# Women's International League for Peace and Freedom (WILPF): the 1915 Hague feminist peace movement, disarmament and women's participation in peace

- Date: 2026-12-12 16:10 (Asia/Shanghai)
- Field: Peace (Nobel Peace Prize track)
- Status: Open — formal statement, NOT proved

## Background

The Women's International League for Peace and Freedom (WILPF) is one of the longest continuously operating feminist peace organizations in the world, growing out of the transnational anti-war movement during the First World War.

**Founding at The Hague in 1915.** In 1914 suffragists across Europe had planned to meet to discuss progress of the women's suffrage movement, but the outbreak of World War I disrupted the plans. On 28 April 1915, 1,136 women's suffrage and peace activists from twelve countries gathered in The Hague, Netherlands, and established the International Women's Committee of Permanent Peace (the official site also calls it the International Women's Congress). Its goal was to develop neutral mediation strategies to end the war and, in the longer term, eradicate the root causes of war. Delegates dispatched women envoys to the heads of state of fourteen countries, urging a peace commission of neutral states to mediate; the effort did not produce a ceasefire, and the war continued for another three years.

**Renaming in 1919 and the move to Geneva.** After the war the women held a second congress in Zurich, Switzerland, and formally adopted the name Women's International League for Peace and Freedom (WILPF). WILPF was among the first to publicly denounce the punitive terms of the Treaty of Versailles, warning that they would sow the seeds of a future war. In the same year the headquarters moved to Geneva to be close to the newly founded League of Nations (later succeeded by the United Nations). The first international president was the American Jane Addams.

**Sustained action across the twentieth century.**
- 1930s: opposed fascism and helped Jewish refugees fleeing Nazi Germany; in 1936 issued the Appeal to the Non-Jews of Europe, denouncing Hitler's persecutions.
- At the founding of the United Nations in 1945, advocated global security grounded in freedom and justice rather than military power and prestige; in 1948 gained consultative status with ECOSOC, helped bring women's rights into the Universal Declaration of Human Rights (1948), and supported the creation of the UN Commission on the Status of Women (CSW).
- 1970s: helped organize the 1974 Geneva NGO Conference Against Apartheid and Colonialism and was active in the 1978 New Delhi International Conference for the Liberation of Southern Africa and Against Apartheid.
- 1980s: launched the Seneca Camp disarmament camp in 1983 and the Women's Budget campaign in 1985, calling for shifting government spending from military budgets to social welfare, education and health care.
- 1995 Beijing World Conference on Women: initiated the Peace Train from Europe to China and helped secure the Women and Armed Conflict section of the Beijing Platform for Action.
- 2000: after years of sustained advocacy, played a key role in the adoption of UN Security Council Resolution 1325 (UNSCR 1325, Women, Peace and Security) and continues to monitor its implementation.
- 2013: participated in advancing the Arms Trade Treaty (ATT); in 2017, as a participating member of the ICAN coalition, helped advance the Treaty on the Prohibition of Nuclear Weapons (TPNW).
- 2015: held the centenary congress in The Hague, reviewing the movement's legacy and renewing its commitment to intersectional feminism.

Today WILPF is a global feminist peace organization with an international secretariat in Geneva and Sections and Groups across 40 to 50-plus countries, working on disarmament, human rights, opposition to militarism, climate justice and feminist economies.

## Proposition

This repository records this Peace-Prize-track direction as an open-problem placeholder and makes no established claim. It can be stated as: can sustained grassroots feminist peace advocacy move states and international mechanisms toward neutral mediation and disarmament, and secure the inclusive participation of women in conflict prevention and peacebuilding. In `Topic.lean`, `candidateStatement` is only the placeholder `True`, and `sorry` marks an open goal that is not a completed proof. Peace-advocacy topics have no natural closed-form mathematical formulation; the Lean scaffold is a formal placeholder only.

## Expected Contribution

If studied further through organizational history and advocacy mechanisms, WILPF can serve as a sample for understanding how grassroots feminist forces have long shaped international peace institutions (the League of Nations, the UN, CSW, UNSCR 1325, the ATT, the TPNW), offering historical reference for policy discussion on disarmament, women's peace participation and conflict prevention.

## Limits and Risks

- "Winner potential" is a topic-selection judgment based on public historical influence and activity; it is not a prediction of an award and does not represent original research by this repository. The WILPF organization itself has never been awarded the Nobel Peace Prize.
- Nobel Peace Prize nominations are kept secret for 50 years, so it cannot be independently verified whether WILPF was ever formally nominated; this repository does not claim a nomination.
- This movement-history summary draws mainly on the organization's official public archives and does not endorse any political position.
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass, and `sorry` is not a completed proof.

## References

1. WILPF official History page (1915 The Hague, 1919 renaming and Geneva, 1930s anti-fascism, 1948 ECOSOC consultative status, 1325 advocacy, ATT, ICAN/TPNW, 2015 centenary): https://www.wilpf.org/history/
2. WILPF 107th anniversary note (1,136 people in 1915, 12 countries, 1919 renaming, coverage of 50-plus countries): https://www.wilpf.org/celebrating-wilpfs-107th-anniversary/
3. WILPF centenary timeline: https://timeline.wilpf.org/
4. WILPF International Programme 2022–2025 (international programme, IKFF mirror PDF): https://www.ikff.no/wp-content/uploads/2022/06/WILPF-Internationa-Programme-2022-202-Congress.pdf

## Delimitation and Exclusions

- From UNSCR 1325: WILPF is the grassroots organization that drove the resolution; this repository records the organization itself, while the 1325 mechanism is registered separately in the central index; the two do not duplicate.
- From ICAN (the 2017 Nobel Peace Prize laureate): the 2017 award went to the ICAN coalition; WILPF was one participating member, not the laureate body, and the organization itself has not won the prize.
- From the Arms Trade Treaty (ATT): WILPF was an advocating participant, not the treaty body; the ATT is registered separately in the central index.
- Already-awarded exclusions: 2026 Navi Pillay; 2025 María Corina Machado; 2024 Nihon Hidankyo; 2023 Narges Mohammadi; 2022 Bialiatski / Memorial / Centre for Civil Liberties; 2021 Ressa / Muratov; also ICBL 1997, ICAN 2017, ICRC, and historically laureated peace organizations and individuals.

## Repository Structure

```
doubao-nobel-wilpf-women-peace-freedom-peace-skill/
├── README.md          # Chinese abstract (this counterpart)
├── README.en.md      # English abstract, aligned section by section with Chinese
├── Topic.lean        # Lean 4 open-problem stub (sorry, not proved)
├── lakefile.toml     # Lake build config; lean_lib / defaultTargets named NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # ignore /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md     # 0.1.0 initial entry, bilingual
```

## Honesty Boundary

"Winner potential" is a topic-selection judgment based on public prominence and influence; it is not an award prediction and does not represent original research. The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass, and `sorry` is not a completed proof.

## License

Apache-2.0
