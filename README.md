# Crystal Structure Atlas｜晶體結構圖鑑

An interactive study page for common ionic crystal structures. Rotate each unit cell in 3D, see which direction sets the lattice parameter *a*, and calculate *a* and density from ionic radii.

常見離子晶體結構的互動整理：可以旋轉 3D 晶胞，標出決定晶格常數 *a* 的接觸方向，輸入離子半徑就能算 *a* 和密度。

**Live demo:** https://1109toro-prog.github.io/crystal-structure-atlas/

![screenshot](screenshot.png)

## Structures
NaCl, CsCl, CaF₂ (fluorite), Li₂O (antifluorite), CdCl₂ / CdI₂, Spinel AB₂O₄, CaTiO₃ (perovskite), CO₂-type (CCP + half octahedral sites)

## Features
- 3D unit cell (drag to rotate), with empty interstitial sites and the contact direction marked
- For each structure: packing, site occupancy, CN, how to get *a*, and a common mistake to avoid
- Calculator: *a* from r⁺ / r⁻, density ρ = nM / (N_A a³), and the tolerance factor for perovskites
- Add your own structures and notes (saved in your browser)

## Why I made it
I made this while studying crystallography, to keep the reasoning for each structure in one place instead of across scattered notes.

## Notes
Built with help from Claude (Anthropic). MIT License.
