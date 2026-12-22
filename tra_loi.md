# Tra loi

- Header: `position: sticky`, diem tua: le cua cua so khi cuon (`top: 0`).
- The mon: `position: relative`, lam diem tua cho nhan tuyet doi ben trong.
- `.new-tag`: `position: absolute`, diem tua: the `.menu-item`; cach tren/phai `0.75rem`, `margin: 0`.
- `.call-button`: `position: fixed`, diem tua: khung nhin (`viewport`); cach phai/duoi `1rem`; `z-index: 20`.
- Footer: tang `padding-bottom` thanh `5rem`.

Neu bo `z-index` cua nut, khi chong lap, the `.menu-item` (`position: relative`) va nut (`position: fixed`) deu la phan tu duoc dinh vi. The mon nam sau nut trong HTML nen o cung muc `z-index` mac dinh, the duoc ve de len nut theo thu tu ve cua trinh duyet. `position: fixed` chi dinh vi tri nut, khong tu dong dam bao nut nam tren moi phan tu; `z-index` tao thu tu lop rieng cho nut.
