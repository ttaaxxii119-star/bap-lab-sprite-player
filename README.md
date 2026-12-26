# Bap Lab · Eight-frame sprite sheet player

An offline HTML Canvas example for adding animated pixel food to a game menu. Open a horizontal PNG, scrub the eight frames or test the loop from 1 to 24 fps. There are no dependencies or build steps.

![Two animated pixel bowls with rising steam](preview.gif)

[Run the example](https://bap-lab-pixel-kitchen.victoriousfox2048.chatgpt.site/example/index.html) · [Make your own strip](https://bap-lab-pixel-kitchen.victoriousfox2048.chatgpt.site/)

## Try it

1. Download the files and open **index.html** in Chrome or Edge. The default bowls are embedded in the file.
2. Switch between bibimbap and ramyeon. Pause and drag the frame slider to check a single frame.
3. Choose **Open PNG** to load your own strip. The file stays in your browser. It should contain eight square frames in one row, up to 4096 × 512 pixels and 4 MB.

## Use the animation

The two sample PNGs measure 256 × 32 pixels. Each frame is 32 × 32. With no padding between frames, multiply the zero-based frame number by 32 to find its left edge. At 8 fps the animation loops in one second.

~~~js
function drawFrame(ctx, image, frame, x, y, zoom = 3) {
  const side = image.naturalHeight
  ctx.imageSmoothingEnabled = false
  ctx.clearRect(x, y, side * zoom, side * zoom)
  ctx.drawImage(image, (frame % 8) * side, 0, side, side,
                x, y, side * zoom, side * zoom)
}
~~~

Use a dedicated transparent canvas for this snippet. In a shared scene, redraw the background instead of clearing the sprite area. The complete example uses animation timestamps to keep playback speed independent of the display refresh rate.

## 한국어

**index.html**을 열고 비빔밥과 라면을 선택해 김 효과를 확인하세요. 재생 속도를 바꾸거나 프레임 슬라이더로 한 컷씩 살펴볼 수 있습니다. **PNG 열기**로 정사각형 8컷을 가로로 붙인 이미지를 불러오세요. 예제 이미지는 한 컷에 32픽셀이며 초당 8컷으로 재생하면 1초마다 반복됩니다. 파일은 브라우저 안에서만 처리합니다.

## Use in projects

You may adapt the example code and use the two sample strips in personal and commercial games, apps and videos. Please do not redistribute the images as standalone assets or asset packs. The code, pixel patterns and text were created with generative AI assistance.

예제 코드를 수정하거나 샘플 시트 두 장을 개인 및 상업용 게임, 앱, 영상에 사용할 수 있습니다. 이미지 자체의 재배포와 에셋 팩 판매는 허용되지 않습니다. 코드와 픽셀 패턴, 설명은 생성형 AI를 활용해 제작했습니다.

The [full Bap Lab kit on Gumroad](https://taxtii.gumroad.com/l/bap-lab?utm_source=github&utm_medium=readme&utm_campaign=baplab-demo) adds an offline editor, 24 preset dishes, 19 animated strips and a bilingual JSON index.
