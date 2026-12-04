<h2 align="left">Hi 👋, I'm Pronay</h2>

###

<p align="left">Curently rusting 🦀</p>

###

<div align="center">
<img align="right" height="150" src="https://c.tenor.com/1MkkBbv_0bgAAAAC/tenor.gif "  />
  
  <img src="https://github-readme-stats.vercel.app/api?username=nayiswftw&hide_title=true&hide_rank=false&show_icons=true&include_all_commits=true&count_private=true&disable_animations=false&theme=dark&locale=en&hide_border=true" height="150" alt="stats graph"  />
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=nayiswftw&locale=en&hide_title=false&layout=compact&card_width=320&langs_count=10&theme=dark&hide_border=true" height="150" alt="languages graph"  />
  <img src="https://streak-stats.demolab.com?user=nayiswftw&locale=en&mode=weekly&theme=dark&hide_border=true&border_radius=5" height="150" alt="streak graph"  />
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=nayiswftw&theme=high-contrast&hide_border=true&hide_title=true&area=true" height="150" alt="activity-graph graph"  />
</div>



###


<br clear="both">

![snake gif](https://github.com/nayiswftw/nayiswftw/blob/output/github-snake-dark.svg)
###



-- ============================================================================
-- ACTIVE CONFIG: WINDOWS-STYLE PRECISION TOUCHPAD & GESTURES
-- ============================================================================

hl.config({
  input = {
    -- Start with numlock on by default.
    numlock_by_default = true,

    -- Increase sensitivity for mouse/trackpad (default: 0).
    -- sensitivity = 0.35,

    touchpad = {
      -- Use natural (inverse) scrolling.
      natural_scroll = true,

      -- Tap to click (1 finger = left, 2 = right, 3 = middle).
      tap_to_click = true,

      -- Use two-finger clicks for right-click instead of lower-right corner.
      clickfinger_behavior = true,

      -- Control the speed of your scrolling.
      scroll_factor = 0.4,

      -- Enable the touchpad while typing.
      disable_while_typing = false,

      -- Disable 3-finger drag so 3-finger swipes work cleanly for gestures.
      drag_3fg = 0,
    },
  },
  gestures = {
    -- Make short flicks commit virtual desktop changes instead of snapping back.
    workspace_swipe_cancel_ratio = 0.25,
  },
})

-- App-specific touchpad scroll speeds.
-- o.window("(Alacritty|kitty)", { scroll_touchpad = 1.5 })
o.window("foot", { scroll_touchpad = 0.4 })
-- o.window("com.mitchellh.ghostty", { scroll_touchpad = 0.2 })


-- 4-Finger Swipe LEFT / RIGHT -> Switch Virtual Desktops (Workspaces)
hl.gesture({ fingers = 4, direction = "horizontal", action = "workspace" })

-- 4-Finger Swipe UP -> Toggle True Fullscreen
hl.gesture({
  fingers = 4,
  direction = "up",
  action = function()
    hl.dispatch(hl.dsp.window.fullscreen({ mode = "fullscreen" }))
  end,
})

-- 4-Finger Swipe DOWN -> Toggle Quake Console
hl.gesture({
  fingers = 4,
  direction = "down",
  action = function()
    hl.dispatch(hl.dsp.workspace.toggle_special("qconsole"))
  end,
})

-- 3-Finger Swipe LEFT / RIGHT -> Switch Windows (Alt-Tab style cycling)
hl.gesture({
  fingers = 3,
  direction = "left",
  action = function()
    hl.dispatch(hl.dsp.window.alter_zorder({ mode = "bottom" }))
    hl.dispatch(hl.dsp.window.cycle_next({ next = false }))
  end,
})
hl.gesture({
  fingers = 3,
  direction = "right",
  action = function()
    hl.dispatch(hl.dsp.window.cycle_next())
    hl.dispatch(hl.dsp.window.bring_to_top())
  end,
})

-- 3-Finger Swipe UP -> Toggle Maximize on active window
hl.gesture({
  fingers = 3,
  direction = "up",
  action = function()
    hl.dispatch(hl.dsp.window.fullscreen({ mode = "maximized" }))
  end,
})

-- 3-Finger Swipe DOWN -> Restore maximized/fullscreen window, or toggle floating
hl.gesture({
  fingers = 3,
  direction = "down",
  action = function()
    local win = hl.get_active_window()
    if win and (win.fullscreen or 0) == 1 then
      hl.dispatch(hl.dsp.window.fullscreen({ mode = "maximized", action = "unset" }))
    elseif win and (win.fullscreen or 0) == 2 then
      hl.dispatch(hl.dsp.window.fullscreen({ mode = "fullscreen", action = "unset" }))
    else
      hl.dispatch(hl.dsp.window.float({ action = "toggle" }))
    end
  end,
})


-- ============================================================================
-- ORIGINAL OMARCHY TEMPLATE BACKUP (Commented out for easy revert)
-- ============================================================================

-- Keep only your personal input overrides here. Uncommented settings below
-- replace Omarchy's defaults.

-- Keyboard layout and options.
-- See https://hypr.land
-- hl.config({
--   input = {
--     -- Use multiple keyboard layouts and switch between them with Left Alt + Right Alt.
--     kb_layout = "us,dk,eu",
--     kb_options = "omarchy:shift_caps_compose,grp:alts_toggle",
--
--     -- Use a specific keyboard variant if needed (e.g. intl for international keyboards).
--     kb_variant = "intl",
--
--     -- Change speed of keyboard repeat.
--     repeat_rate = 40,
--     repeat_delay = 250,
--
--     -- Start with numlock on by default.
--     numlock_by_default = true,
--
--     -- Increase sensitivity for mouse/trackpad (default: 0).
--     sensitivity = 0.35,
--
--     -- Turn off mouse acceleration (default: adaptive).
--     accel_profile = "flat",
--
--     touchpad = {
--       -- Use natural (inverse) scrolling.
--       natural_scroll = true,
--
--       -- Use two-finger clicks for right-click instead of lower-right corner.
--       clickfinger_behavior = true,
--
--       -- Control the speed of your scrolling.
--       scroll_factor = 0.4,
--
--       -- Enable the touchpad while typing.
--       disable_while_typing = false,
--
--       -- Left-click-and-drag with three fingers.
--       drag_3fg = 1,
--     },
--   },
-- })

-- App-specific touchpad scroll speeds.
-- o.window("(Alacritty|kitty)", { scroll_touchpad = 1.5 })
-- o.window("foot", { scroll_touchpad = 2.0 })
-- o.window("com.mitchellh.ghostty", { scroll_touchpad = 0.2 })

-- Enable touchpad gestures for changing workspaces.
-- See https://hypr.land
-- hl.gesture({ fingers = 3, direction = "horizontal", action = "workspace" })

-- Enable touchpad gestures for moving focus (helpful on scrolling layout).
-- hl.gesture({ fingers = 3, direction = "left", action = function() hl.dispatch(hl.dsp.focus({ direction = "l" })) end })
-- hl.gesture({ fingers = 3, direction = "right", action = function() hl.dispatch(hl.dsp.focus({ direction = "r" })) end })
