# `draw_algorithm.md` — 수직 스트립 렌더링 및 텍스처 샘플링

DDA로 구한 수직 투영 거리(`perpWallDist`)와 충돌 면(`side`)을 바탕으로, **각 화면 열(Column)에 천장·텍스처 벽·바닥을 그리고 프레임 버퍼로 출력하는 알고리즘**을 정리했습니다.

---

## 1. 수직 스트립(Vertical Strip) 투영

원근 투영에서 화면에 그려지는 벽의 높이는 카메라 평면까지의 수직 거리(`perpWallDist`)에 반비례합니다. 화면 높이가 $H$일 때:

$$\text{lineHeight} = \left\lfloor \frac{H}{\text{perpWallDist}} \right\rfloor$$

- `perpWallDist`가 0에 가까울 때 0 나눗셈이나 정수 오버플로를 막기 위해 최소 하한값(예: `1e-6`)을 보장합니다.
- 벽의 중심이 화면 수직 중앙($H / 2$)에 오도록 시작·끝 픽셀 행을 계산하고 화면 범위 $[0, H - 1]$로 클램핑합니다.

```c
draw_start = -line_height / 2 + screen_h / 2;
if (draw_start < 0)
    draw_start = 0;

draw_end = line_height / 2 + screen_h / 2;
if (draw_end >= screen_h)
    draw_end = screen_h - 1;
```

각 수직 열 $x$는 세 구간으로 나뉩니다.

| 수직 구간 ($y$) | 렌더링 대상 | 색상 출처 |
| --- | --- | --- |
| `0` \~ `draw_start - 1` | 천장 (Ceiling) | `.cub` 파일 `C` RGB 색상 |
| `draw_start` \~ `draw_end` | 벽면 (Wall) | 충돌 방향에 맞는 XPM 텍스처 샘플링 |
| `draw_end + 1` \~ `screen_h - 1` | 바닥 (Floor) | `.cub` 파일 `F` RGB 색상 |

---

## 2. 벽면 방향(E/W/S/N) 판별

DDA 결과의 충돌 면(`side`)과 광선 방향(`rayDirX`, `rayDirY`)의 부호로 플레이어가 바라보고 있는 벽의 방위를 결정합니다.

| 충돌 축 (`side`) | 광선 방향 조건 | 충돌한 벽면 | 선택 텍스처 |
| --- | --- | --- | --- |
| `side == 0` (세로 격자선) | `rayDirX > 0` | 서쪽 면 (광선이 동쪽으로 진행) | `WE` (West) |
| `side == 0` (세로 격자선) | `rayDirX < 0` | 동쪽 면 (광선이 서쪽으로 진행) | `EA` (East) |
| `side == 1` (가로 격자선) | `rayDirY > 0` | 북쪽 면 (광선이 남쪽으로 진행) | `NO` (North) |
| `side == 1` (가로 격자선) | `rayDirY < 0` | 남쪽 면 (광선이 북쪽으로 진행) | `SO` (South) |

> 프로젝트 좌표계(남쪽이 `+Y`인지 `-Y`인지)에 따라 `NO`/`SO` 매핑은 반대일 수 있으므로, 맵 좌표계 정의와 일치하도록 검증합니다.

---

## 3. 텍스처 UV 매핑

### 3.1. 수평 텍스처 좌표 (`wallX` → `texX`)
광선이 벽면의 어느 지점에 정확히 닿았는지 실수 좌표의 소수부(`wallX` $\in [0, 1)$)를 구합니다.

- `side == 0` (세로 벽): `wallX = posY + perpWallDist * rayDirY`
- `side == 1` (가로 벽): `wallX = posX + perpWallDist * rayDirX`
- 소수부 추출: `wallX -= floor(wallX)`

이를 텍스처 너비 `texW`에 곱해 정수 열 인덱스 `texX`로 변환합니다.

```c
tex_x = (int)(wall_x * (double)tex->width);
if ((side == 0 && ray_dir_x < 0) || (side == 1 && ray_dir_y > 0))
    tex_x = tex->width - tex_x - 1;
```

- **좌우 반전 보정**: 광선이 음의 방향(`side == 0 && rayDirX < 0`) 또는 양의 Y 방향(`side == 1 && rayDirY > 0`)으로 벽을 바라볼 때 텍스처가 거울상으로 뒤집히는 것을 막기 위해 `texW - texX - 1`로 반전합니다.

### 3.2. 수직 텍스처 좌표 (`step`, `texPos` → `texY`)
화면 1픽셀을 아래로 내려갈 때 텍스처에서 이동해야 할 행 간격 `step`과 초기 위치 `texPos`를 계산합니다.

```c
step = (double)tex->height / (double)line_height;
tex_pos = (draw_start - screen_h / 2.0 + line_height / 2.0) * step;
```

- 벽이 화면보다 커서 `draw_start == 0`으로 클램핑된 경우에도, `tex_pos` 공식이 화면 위로 잘려 나간 부분만큼 텍스처 시작 행을 정확히 건너뛰어 줌으로써 가까이 다가가도 텍스처가 찌그러지지 않습니다.
- 픽셀마다 `tex_pos += step`으로 누적하며, 텍스처 메모리 범위를 벗어나지 않도록 `tex_y`를 `[0, tex->height - 1]`로 제한합니다.

```c
for (y = draw_start; y <= draw_end; y++)
{
    tex_y = (int)tex_pos;
    if (tex_y < 0)
        tex_y = 0;
    else if (tex_y >= tex->height)
        tex_y = tex->height - 1;
    tex_pos += step;
    color = get_texture_pixel(tex, tex_x, tex_y);
    put_pixel_to_buffer(&frame, x, y, color);
}
```

---

## 4. MiniLibX 오프스크린 이미지 버퍼 렌더링

### 4.1. `mlx_pixel_put` 대신 이미지 버퍼를 쓰는 이유
- `mlx_pixel_put`은 픽셀마다 X11/윈도우 시스템에 직접 그리기 요청을 보내므로 해상도가 커질수록 프레임 드롭과 화면 깜빡임(flickering)이 심해집니다.
- 대신 `mlx_new_image`로 생성한 메모리 버퍼에 프레임 전체 픽셀을 먼저 기록한 뒤, 프레임 끝에 `mlx_put_image_to_window`를 **1회만 호출**해 출력합니다.

### 4.2. 메모리 오프셋 계산
`mlx_get_data_addr`로 얻은 `addr`, `bits_per_pixel(bpp)`, `line_length`를 사용해 좌표 `(x, y)`의 바이트 주소를 직접 계산합니다.

$$\text{offset} = y \times \text{line\_length} + x \times \left(\frac{\text{bpp}}{8}\right)$$

```c
void    put_pixel_to_buffer(t_img *img, int x, int y, unsigned int color)
{
    char    *dst;

    if (x < 0 || x >= img->width || y < 0 || y >= img->height)
        return ;
    dst = img->addr + (y * img->line_length + x * (img->bpp / 8));
    *(unsigned int *)dst = color;
}
```

- 텍스처 픽셀 읽기(`get_texture_pixel`)도 동일한 오프셋 공식으로 XPM 이미지 버퍼에서 `unsigned int` 색상값을 읽어옵니다.
- `C`/`F`의 RGB 값 `(r, g, b)`는 24비트 정수 `(r << 16) | (g << 8) | b`로 패킹해 사용합니다.

---

## 5. 1프레임 렌더링 전체 의사코드

```text
for x = 0 to screen_w - 1:
    1. cameraX = 2 * x / screen_w - 1
    2. rayDir  = dir + plane * cameraX
    3. DDA 실행 -> (hit_wall, side, perpWallDist)
    4. lineHeight, drawStart, drawEnd 계산
    5. (side, rayDir)로 벽면 텍스처 선택 (NO/SO/WE/EA)
    6. wallX, texX (좌우 반전 보정 포함) 계산
    7. step, texPos 계산
    8. y = 0 .. drawStart - 1       : 천장 색 기록
       y = drawStart .. drawEnd     : 텍스처 샘플링 색 기록
       y = drawEnd + 1 .. screen_h-1: 바닥 색 기록

mlx_put_image_to_window(mlx, win, frame.img, 0, 0)
```

---

## 6. 관련 문서
- 광선·DDA·어안 렌즈 보정 수식: [`math.md`](./math.md)
- 전체 파싱·루프·종료 흐름: [`flow.md`](./flow.md)
