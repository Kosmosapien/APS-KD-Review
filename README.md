# AI Photo Studio · Noite · KD V2

**Galeria navegável diretamente no GitHub.** Não depende do GitHub Pages ou de Actions.

[**Abrir primeira amostra**](review/aps60_s_03092_008192.md)

42 amostras sintéticas de validação e 2 de treino. Comparação de saídas RAW dos dois braços, Original, Teacher RAW e Teacher QA. Cada caso inclui rosto, olhos e lábios; toque na imagem para ampliá-la. Quatro casos possuem todos os 33 checkpoints.

## Métricas finais (64 pares de validação)

| Métrica | A RGB | B RGB + KD |
|---|---:|---:|
| MAE global | 6.27 | 6.38 |
| MAE ocular | 11.99 | 12.53 |
| MAE labial | 14.00 | 14.34 |
| MAE pele | 8.93 | 8.66 |
| Intensidade pele | 79.0% | 76.8% |

## Amostras

1. [aps60_s_03092 · Validação](review/aps60_s_03092_008192.md) — 33 checkpoints
2. [aps60_s_01401 · Validação](review/aps60_s_01401_008192.md) — 33 checkpoints
3. [aps60_s_00625 · Validação](review/aps60_s_00625_008192.md)
4. [aps60_s_00248 · Validação](review/aps60_s_00248_008192.md)
5. [aps60_s_02186 · Validação](review/aps60_s_02186_008192.md)
6. [aps60_s_01456 · Validação](review/aps60_s_01456_008192.md)
7. [aps60_s_03471 · Validação](review/aps60_s_03471_008192.md)
8. [aps60_s_00762 · Validação](review/aps60_s_00762_008192.md)
9. [aps60_s_02486 · Validação](review/aps60_s_02486_008192.md)
10. [aps60_s_01094 · Validação](review/aps60_s_01094_008192.md)
11. [aps60_s_03150 · Validação](review/aps60_s_03150_008192.md)
12. [aps60_s_01486 · Validação](review/aps60_s_01486_008192.md)
13. [aps60_s_00551 · Validação](review/aps60_s_00551_008192.md)
14. [aps60_s_02601 · Validação](review/aps60_s_02601_008192.md)
15. [aps60_s_00240 · Validação](review/aps60_s_00240_008192.md)
16. [aps60_s_02721 · Validação](review/aps60_s_02721_008192.md)
17. [aps60_s_01444 · Validação](review/aps60_s_01444_008192.md)
18. [aps60_s_00857 · Validação](review/aps60_s_00857_008192.md)
19. [aps60_s_00663 · Validação](review/aps60_s_00663_008192.md)
20. [aps60_s_02548 · Validação](review/aps60_s_02548_008192.md)
21. [aps60_s_00907 · Validação](review/aps60_s_00907_008192.md)
22. [aps60_s_01462 · Validação](review/aps60_s_01462_008192.md)
23. [aps60_s_00340 · Validação](review/aps60_s_00340_008192.md)
24. [aps60_s_02332 · Validação](review/aps60_s_02332_008192.md)
25. [aps60_s_02080 · Validação](review/aps60_s_02080_008192.md)
26. [aps60_s_00958 · Validação](review/aps60_s_00958_008192.md)
27. [aps60_s_00118 · Validação](review/aps60_s_00118_008192.md)
28. [aps60_s_00169 · Validação](review/aps60_s_00169_008192.md)
29. [aps60_s_03551 · Validação](review/aps60_s_03551_008192.md)
30. [aps60_s_01984 · Validação](review/aps60_s_01984_008192.md)
31. [aps60_s_00407 · Validação](review/aps60_s_00407_008192.md)
32. [aps60_s_03170 · Validação](review/aps60_s_03170_008192.md)
33. [aps60_s_01204 · Validação](review/aps60_s_01204_008192.md)
34. [aps60_s_00336 · Validação](review/aps60_s_00336_008192.md)
35. [aps60_s_02141 · Validação](review/aps60_s_02141_008192.md)
36. [aps60_s_02427 · Validação](review/aps60_s_02427_008192.md)
37. [aps60_s_00411 · Validação](review/aps60_s_00411_008192.md)
38. [aps60_s_01463 · Validação](review/aps60_s_01463_008192.md)
39. [aps60_s_02599 · Validação](review/aps60_s_02599_008192.md)
40. [aps60_s_01667 · Validação](review/aps60_s_01667_008192.md)
41. [aps60_s_02411 · Validação](review/aps60_s_02411_008192.md)
42. [aps60_s_00729 · Validação](review/aps60_s_00729_008192.md)
43. [aps60_s_03702 · Treino](review/aps60_s_03702_008192.md) — 33 checkpoints
44. [aps60_s_06870 · Treino](review/aps60_s_06870_008192.md) — 33 checkpoints

Somente faces sintéticas SFHQ (CC0 declarada no manifesto). Nenhuma foto real ou peso do modelo publicado. Resultados de pesquisa, sem pós-processamento.
