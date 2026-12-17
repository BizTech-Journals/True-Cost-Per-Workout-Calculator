# True Cost-Per-Workout Calculator

A single-file web calculator built for Biz Tech Journals (@biz_tech_journals).
It works out a viewer's real cost per gym workout from their membership fee,
joining fee, membership duration and actual visits, and gives a
renew / downgrade / cancel-or-pause verdict.

## Features

- **Cost-per-workout calculation**: Computes the true cost per workout by dividing total paid (membership + joining fee) by total actual workouts over the full term
- **Smart verdict system**: Provides actionable recommendations based on your attendance:
  - **Renew — just barely**: You're right at the break-even line
  - **Renew — you beat the model**: You're well past break-even, negotiate a better tier
  - **Downgrade**: You go enough to want access, but not enough for this plan
  - **Cancel or pause**: You're paying for zero workouts or well below break-even
- **Membership billing options**: Choose between monthly payments or upfront total payment
- **Custom currency support**: Select from INR, USD, GBP, EUR, or AED
- **Preset member profiles**: Quick-start with common patterns (ghost member, January optimist, weekend warrior, gym rat)
- **Visual workout bars**: See cost-per-workout across different attendance levels (0–30 visits/month)
- **Sticky mobile bar**: Persistent bottom bar on mobile showing your current cost and verdict
- **One-click copy/download**: Copy your result or download a share card image
- **Responsive design**: Works from mobile to desktop, with layout switching at 880px breakpoint
- **Dark mode support**: Automatically adapts to system color scheme preferences
- **Accessibility**: Semantic HTML, ARIA labels, focus-visible outlines, screen-reader friendly

## How it works

1. Enter your membership fee, joining fee (if any), and duration in months
2. Indicate billing frequency (monthly or upfront total)
3. Set your actual average visits per month using the slider
4. Adjust what you consider a "fair value" per workout with the target slider
5. View your verdict, cost per workout, and recommendations

