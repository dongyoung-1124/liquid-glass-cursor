# Liquid Glass Cursor

![Liquid Glass Cursor demonstration recorded in OBS](https://raw.githubusercontent.com/dongyoung-1124/liquid-glass-cursor/main/liquid-glass-cursor-preview.gif)

Bring the fluid, responsive feel of Apple's Liquid Glass to Windows with a highly customizable native cursor.

## Visual Features
- Real-time glass refraction and background blur
- Chromatic dispersion, Fresnel highlights and adjustable curvature
- Animated gradient rings with customizable glow
- Adaptive contrast and precision hotspot marker
- Smooth shape transitions for text, resize and loading states

## Motion & Interaction
- Physics-inspired movement, drag and click animations
- Responsive scroll effects and spring-based morphing
- Interactive cursor resizing with a customizable shortcut
- Optional extended outer window-resize hit areas (off by default)

## Performance & Compatibility
- Direct3D 11 GPU-accelerated optical shading with automatic CPU shading fallback
- Adaptive refresh rate with support for up to 240 FPS updates
- Native Windows cursor rendering, intended for screen recording and sharing; recorder methods may differ
- Per-application exclusions for compatibility; app-specific cursor replacement is opt-in

## Controls
- Set an optional live-sizing shortcut under Cursor shape & states.
- Configure or clear the pause/resume shortcut in the same section.
- Empty shortcuts are disabled. An unavailable shortcut is not replaced automatically.
- The public defaults leave global shortcuts, app-specific cursor replacement and expanded resize hit areas disabled. The glass appearance is unchanged.

## Notes
Screen pixels are sampled locally for the glass effect.
Performance and compatibility may vary by system and application. Earlier build footage recorded with OBS Windows Graphics Capture showed live glass styling; desktop recording with NVIDIA capture showed horizontal cursor artifacts. Capture compatibility is not guaranteed. Remove or disable other system cursor replacement tools before enabling this mod. This mod is experimental. Native cursor images are restored on normal shutdown; if a host is forcibly terminated, restarting the mod or reapplying the Windows cursor scheme restores the cursor.
The optional application-cursor bridge and extended resize area can be disabled for compatibility.

Developed by **DongYoung**.
