mod: Use deepseek to optimize branchless operations and Gemini to optimize sse2 assembly encoding: VP8Decode.
     In tests using 4K images, libwebp.dll takes 200ms; this SSE2 branch takes 300ms (64-bit) and 350ms (32-bit), while the original author's code takes 700ms.
     
# Webp for Delphi and Lazarus

Can encode and decode without any DLLs or other binaries.

## Usage

Add WebpImageX to your uses, then:
```
Image1.Picture.LoadFromFile('test.webp');
```

## Saving
```
var web: TWebpImage;
    Bmp: TBitmap;
begin
  Bmp := TBitmap.Create;
  Bmp.LoadFromFile('test.bmp');

  web := TWebpImage.Create;
  web.Assign(Bmp);
  Bmp.Free;

  web.SaveToFile('out.webp');
  web.free;
end;
```

## Playing animations

```
   uses WebPAnimate, ...;

  Player := TWebPAnimate.Create(Self);
  Player.Parent  := Self;
  Player.Align   := alClient;
  Player.Stretch := True;
  Player.AutoPlay := True;
  Player.LoadFromFile('anim.webp');
```
## Extracting frames from animations

```
   uses WebPAnimated;

   Anim := TWebPAnimation.Create;
   Anim.LoadFromFile('anim.webp');
   for i := 0 to Anim.FrameCount - 1 do
     Anim.Frames[i].SaveToFile('frame.bmp');
   Anim.Free;
```

## Compatibility

WebP decoding was tested and works:
- on Windows in Delphi/Lazarus 
- on Linux Mint in Lazarus.
