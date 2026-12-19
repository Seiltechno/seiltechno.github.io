---
title: 반도체 샤워헤드 홀, 치수 측정과 Burr 외관검사를 한 번에
title_en: Hybrid VMM — Hole Dimension and Burr Inspection in One Image Capture
type: appnote
maker: HandingOptical
own: true
date: '2026-12-19'
author: ㈜세일테크노 기술영업팀
customer: ''
country: ''
industry: 반도체·정밀가공
products:
- hybrid-mi
- Hybrid HoleLink
image: /assets/img/cases/hybrid-vmm/hybrid-vmm-live-screen.jpg
original_url: ''
pdf: /assets/downloads/presentations/hybrid-vmm-showerhead-proposal.pdf
pdf_label: 제안서 PDF 보기 ↗
gallery:
- /assets/img/cases/hybrid-vmm/hole-ok-photo.jpg
- /assets/img/cases/hybrid-vmm/hole-ng-photo.jpg
- /assets/img/cases/hybrid-vmm/holelink-ng-review.jpg
- /assets/img/cases/hybrid-vmm/holelink-hole-map.jpg
- /assets/img/cases/hybrid-vmm/holelink-map-overview.jpg
- /assets/img/cases/hybrid-vmm/holelink-map-zoom.jpg
- /assets/img/cases/hybrid-vmm/holelink-measure-link.jpg
- /assets/img/cases/hybrid-vmm/holelink-report.jpg
excerpt: 수천 개 홀의 치수와 Burr·이물을 한 번의 이미지 취득으로 함께 판정하고, 성적서까지 자동으로 작성합니다.
order: 10
---
**과제** — 반도체 샤워헤드는 수천 개의 미세 홀로 이루어져 있습니다. 치수는 측정기로 재고 Burr와 이물은 현미경으로 다시 보느라 같은 제품을 두 번 확인해야 하고, 육안 판정은 검사자마다 결과가 다르며 성적서로 남지 않습니다.

**측정만으로 부족한 이유** — 측정기는 홀 가장자리의 점들로 원을 계산하면서 튀어나온 Burr나 이물을 벗어난 점으로 걸러냅니다. 그래서 지름은 합격인데 가장자리에 Burr가 남은 홀이 생길 수 있습니다.

**해결** — 하이브리드 VMM은 홀마다 이동하며 치수를 재고 이미지를 저장합니다. Hybrid HoleLink 소프트웨어는 같은 이미지로 Burr 높이·결함 길이·결함 면적을 계산해 OK/NG와 사유를 판정합니다. 이미지를 따로 다시 찍지 않아 검사로 인한 사이클 타임 증가가 거의 없습니다.

**검사 흐름** — 레시피 선택(CAD 도면으로 한 번 작성) → 기준 홀 2~3개로 위치 자동 보정 → 측정·이미지 취득 → 자동 판정 → 고객 양식 엑셀 성적서 기록. 처음 레시피를 만든 뒤에는 버튼 하나로 진행됩니다.

**검증 결과** — 시험 제품 3,292홀 기준으로 홀 지도에 도면 위치 그대로 결과를 표시했습니다. 사진 5,000장 연속 검사에서 누락 0장, 판정 시간은 사진 한 장당 평균 약 0.1초(102 ms)였고, 실제 제품 3,000홀을 VMM 측정과 동시에 검사 완료했습니다.

**결과 활용** — NG 홀은 결함 위치가 표시된 사진으로 바로 재확인하고(1 NG 확인 · 2 이상 없음 · 3 보류), NG가 특정 구역에 몰리는지 홀 지도에서 확인해 가공 공구·조건 점검에 활용합니다. 성적서에는 요약, 홀별 판정, NG 사진, VMM 측정값이 함께 들어가고 LOT·시리얼별 폴더에 보관됩니다.

> 샤워헤드 · 소켓 등 백라이트로 홀을 볼 수 있는 제품에 적용합니다. 샘플을 보내 주시면 안산 데모센터에서 시험 검사 후 결과 보고서를 드립니다. 자세한 내용은 고객지원 › 자료실의 제안서를 참고해 주십시오.
