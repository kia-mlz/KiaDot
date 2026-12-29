# @KiaDot/kia.academy

**کیا — دپارتمان آموزش** — این پکیج مثل یک **پروژهٔ جدا** توسعه می‌یابد و فقط به
هستهٔ مشترک (`@kia./platform` + `@kia./shared`) وابسته است.

## نقشهٔ پوشه‌ها →

| `courses/` 
| `lessons/` 
| `teachers/` 
| `students/` 
| `learning-paths/`
| `certificates/` 



## دستورات

```bash
pnpm --filter @KiaDot/kia.academy build      # tsc → dist/
pnpm --filter @KiaDot/kia.academy typecheck
pnpm --filter @KiaDot/kia.academy test       # jest (۷ spec)
pnpm --filter @KiaDot/kia.academy lint
```
