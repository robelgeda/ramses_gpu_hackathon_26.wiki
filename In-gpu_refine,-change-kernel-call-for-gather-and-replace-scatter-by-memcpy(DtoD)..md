Following Claude suggestions, I change the kernel launch geometry to avoid cache misses in the gather_hydro kernel and I replaced the scatter_hydro kernel by a memcpy(devicetodevice). Seems to improve things a bit.
<img width="1556" height="527" alt="Screenshot 2026-05-21 at 2 16 22 PM" src="https://github.com/user-attachments/assets/0263bb0a-1ca6-46ac-849a-54eda3b0b6fa" />
<img width="1554" height="525" alt="Screenshot 2026-05-21 at 2 16 10 PM" src="https://github.com/user-attachments/assets/f415b4d1-e305-42a8-bfd5-ef2bfe2fafe6" />
