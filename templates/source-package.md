# 每日看板 · 完整源码包（公开脱敏版，原样复刻用）

这是「每日看板」空间的**完整源码模板**，不是规格描述。目标是让复刻方的 Muse 建出与原版**完全一样**的 UI 和功能，数据用使用者自己的。

> **脱敏说明（公开版）**：本包不含任何真实健康数据、简报内容、邮箱或令牌，也没有数据快照附录。天气城市是占位符（「示例城市」+ 示例坐标 30.0/120.0），复刻时换成自己的城市。`references/ui-spec.md` 的截图全部用虚构示例数据拍摄（示例步数/睡眠/心率/天气/简报），只用于对照 UI，不是任何人的真实数据。

## 本版要点（复刻时逐项核对）

- **蓝粉渐变 + 毛玻璃卡**：背景 `linear-gradient(180deg,#9fc3de 0%,#c3d4e8 30%,#f3d9e2 62%,#fdf6ec 100%)`，卡片 `rgba(255,255,255,0.55)` + backdrop-blur，圆角 16px（rounded-2xl）；深藏青字 `#1e3a5f`、次要字 `#5a7290`、梅子色强调 `#8e4a6b`。颜色全部写在 `App.tsx` 顶部常量与 `theme.css`，逐字抄。
- **版式顺序固定**：今日简报（大号日期+农历+节日/节气徽章+一句话摘要+同步按钮）→ 健康三卡（昨夜睡眠/昨日步数/静息心率）→ 异常提醒/运动卡 → 近 7 天趋势（睡眠柱状+平均、步数柱状、静息心率折线）→ 睡眠构成条 → 更多健康数据小砖 → 健康简报（图示化）→ 天气+穿衣。不要增删区块、不要换顺序。
- **健康简报图示化**：日期徽章+一句话结论、关键指标小卡（图标+状态色徽章）、活动/睡眠短句要点行、建议编号卡、异常提醒独立醒目卡；可折叠。有异常时健康三卡下方有一条提醒条，点击跳到简报。
- **数据口径**：部分同步标「阶段值」、缺失写「暂无数据」绝不补数；趋势缺失断点不插值；异常波动与运动上主卡规则见 SKILL.md。
- **农历/节气/法定假期**：农历与二十四节气按天文历法实时计算（`actions.ts` 内算法，勿换 Intl 中国历）；法定放假/补班只标已公布年份（2026、2027），未公布不猜。
- **Widget**：Glance 布局（最近一晚睡眠大数字+昨日步数/静息心率/今日天气三行），`client/src/Widget.tsx` + widget-kit 逐字复制。

## 给复刻方 Muse 的说明（务必照做）

1. **逐字复制，不要重新设计。** 本文件后半部分每个以 FILE 标记开头的段落（HTML 注释形式，标记后跟相对路径）就是该文件的完整内容，路径相对于空间根目录。把每个文件原样写到空间的对应路径；脚手架/旧版里已有的同名文件以本包内容覆盖。不要增删页面、不要加底部导航栏、不要改布局/文案/颜色/组件顺序。更新已有空间时同样整文件覆盖，不要只挑改动行拼凑。
2. **仅有的适配**：① 天气城市——`server/src/actions.ts` 的 `CITY_NAME`/`LAT`/`LON` 换成自己的城市名与坐标，界面文案里的「示例城市」（`App.tsx` 天气标题与页脚、`Widget.tsx`、actions 描述）全量替换成城市名；② 数据平台——模板默认 Apple Health（health-cli `--provider healthkit`、界面「Apple Health」字样）；数据在 Health Connect 时把 `healthTaskMessage` 里的 provider 换成 `healthconnect`、界面字样换成「Health Connect」；③ `space.json` 的 `slug`/`platformVersion` 用新空间自己的（`name` 保持「每日看板」，targets 保持 mobile/desktop/widget）；`package.json` 的 `name` 可改，依赖保持一致。`icon.webp` 是空间图标（base64 内嵌），运行时若不允许直接放图标文件就忽略它，不影响页面。
3. **数据库**：结构以 `server/src/schema.ts` 为准（snapshot / briefing 两张表），迁移 `drizzle/0001`–`0004` 按顺序应用到空库（0001 是脚手架表、0002 换成 snapshot、0003 建 briefing、0004 加 structured_json 列，都不种数据）。更新已有空间时只补缺失的迁移，不要重跑已应用迁移。**不要复制任何人的 app.db**（里面是真实健康数据，本包不含任何数据）。
4. **数据**：本包**不含任何健康数据**。新建空间初始为空：点「同步」或等定时刷新，由使用者的 Muse 经 health-cli 读取其可穿戴设备同步到手机健康平台（Apple Health 或 Health Connect）的数据，经 `saveHealthData` 回存填入；天气由 Open-Meteo 按配置城市拉取。绝不预填示例数据冒充真实数据——`references/ui-spec.md` 第 4 节的虚构示例只用于自测验收，自测完必须用真实同步覆盖/清掉。已有空间更新 UI 时不要动现有数据。
5. **健康简报**：由使用者的 Muse 每晚生成，经 `saveBriefing` 写入（结构化短句：metrics 指标小卡、activityPoints/sleepPoints 要点、suggestionItems 建议卡、alert 异常提醒；不要写大段文字）。推送只发一句短通知让用户点开看板，不发长文本。
6. **定时刷新**（可选但原版有）：每天 00:00（Asia/Shanghai）调 `refreshDashboard` 的定时任务；简报生成任务每晚在刷新后写 `saveBriefing`。
7. **验收标准**：对照 `references/ui-spec.md` 示例截图逐区自查；用第 4 节虚构示例数据自测口径（昨夜睡眠 7.5 小时/质量 88、昨日步数 8600/参考 108%、静息心率 57、近 7 天平均睡 7.4 小时共 7 晚、简报指标卡 8600/7.3/96/57、示例天气多云 24°/17°），数字对不上就是导入或计算口径错了，先修再交付；自测完清掉示例数据再正式使用。


## 文件清单（31 个文件）

| 路径 | 字节 | SHA-256（前 12 位） |
|---|---|---|
| `space.json` | 379 | `8feebd5f3a6a` |
| `package.json` | 948 | `a94cdd40967c` |
| `bunfig.toml` | 497 | `77c99038fe2c` |
| `tsconfig.base.json` | 635 | `1000b5fb48ce` |
| `client/index.html` | 595 | `9e2af3359fe0` |
| `client/build.mjs` | 361 | `e828666e5d50` |
| `client/tsconfig.json` | 430 | `d9cc6609a832` |
| `client/src/main.tsx` | 1466 | `44216f245490` |
| `client/src/App.tsx` | 49575 | `486bba8c781b` |
| `client/src/Widget.tsx` | 1672 | `232b7e14e365` |
| `client/src/api.ts` | 935 | `b37eff4d0ae1` |
| `client/src/spaceTarget.ts` | 3421 | `62d97c22c777` |
| `client/src/globals.d.ts` | 24 | `35d26ea66c86` |
| `client/src/theme.css` | 1807 | `544ba56550e2` |
| `client/src/widget-kit/index.ts` | 6697 | `99bb7b377297` |
| `client/src/widget-kit/host.ts` | 1334 | `ba20a929444a` |
| `client/src/widget-kit/WidgetFrame.tsx` | 3049 | `debee0de8d43` |
| `client/src/widget-kit/layouts.tsx` | 29287 | `14d1eec3cc85` |
| `client/src/widget-kit/primitives.tsx` | 17097 | `9422f6341327` |
| `client/src/widget-kit/widget.css` | 24860 | `535e2ea96afd` |
| `server/tsconfig.json` | 343 | `5698f6c130a8` |
| `server/src/schema.ts` | 1373 | `81893ebfc814` |
| `server/src/actions.ts` | 54021 | `7541a388c7f9` |
| `drizzle/0001_initial.sql` | 265 | `9d0ce3a41045` |
| `drizzle/0002_dashboard_snapshot.sql` | 258 | `be00bb484f60` |
| `drizzle/0003_add_briefing_table.sql` | 228 | `3d6f30f3df27` |
| `drizzle/0004_briefing_structured_fields.sql` | 54 | `1bb60f504d18` |
| `drizzle/meta/_journal.json` | 644 | `fa72c7004347` |
| `DATA-PLAN.md` | 2528 | `e62fcef7003c` |
| `AGENTS.md` | 1068 | `91dcc9f60559` |
| `icon.webp` | 28654 | `6808015a7b71` |

---

# 源码全文

## `space.json`

<!-- FILE: space.json -->

```json
{
  "description": "A daily board showing last night's sleep, steps, resting heart rate, 7-day health trends, sleep composition, and today's weather with clothing advice.",
  "entry": "client/dist/index.html",
  "name": "每日看板",
  "platformVersion": 33,
  "runtime": "typescript",
  "slug": "mei-ri-kan-ban",
  "targets": [
    "mobile",
    "desktop",
    "widget"
  ]
}
```

## `package.json`

<!-- FILE: package.json -->

```json
{
  "name": "hatch-ts-space-mei-ri-kan-ban",
  "private": true,
  "type": "module",
  "packageManager": "bun@1.3.10",
  "scripts": {
    "typecheck": "bun x tsc --noEmit -p client/tsconfig.json && bun x tsc --noEmit -p server/tsconfig.json",
    "build": "bun run build:server && bun run build:client",
    "build:server": "cd server && bun build ./src/actions.ts --target=bun --outfile=./dist/actions.js",
    "build:client": "bun ./client/build.mjs"
  },
  "dependencies": {
    "@hatch/space-sdk": "file:/opt/hatch/skills/spaces/ts-runtime/dist/space-sdk.tgz",
    "@tanstack/react-query": "5.100.10",
    "drizzle-orm": "0.45.2",
    "react": "19.2.5",
    "react-dom": "19.2.5",
    "recharts": "2.15.3",
    "zod": "4.4.3"
  },
  "devDependencies": {
    "@types/bun": "1.4.2",
    "@types/react": "19.2.14",
    "@types/react-dom": "19.2.3",
    "tailwindcss": "4.1.13",
    "tailwindcss-safe-area": "1.3.0",
    "typescript": "5.6.3"
  }
}
```

## `bunfig.toml`

<!-- FILE: bunfig.toml -->

```toml
[install]
linker = "hoisted"
auto = "disable"
saveTextLockfile = true

# Each TypeScript web artifact gets its OWN bun install cache. The shared
# ~/.bun/install/cache/ is owned by hatch-daemon; if a TS web artifact install ran
# under a different uid (e.g. a developer testing via `sudo -u hatch`), the
# shared cache would acquire entries the daemon can't overwrite later
# (ENOTEMPTY on @hatch/space-sdk et al when bun renames the .tmp slot).
[install.cache]
dir = ".bun-cache"
disable = false
```

## `tsconfig.base.json`

<!-- FILE: tsconfig.base.json -->

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Preserve",
    "moduleDetection": "force",
    "moduleResolution": "bundler",
    "allowJs": true,
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "strict": true,
    "noImplicitAny": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "isolatedModules": true,
    "incremental": true,
    "tsBuildInfoFile": "./.tsbuildinfo"
  }
}
```

## `client/index.html`

<!-- FILE: client/index.html -->

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no" />
    <meta name="color-scheme" content="light dark" />
    <!-- Empty inline icon: stops the browser fetching /favicon.ico, which
         lives outside the space's routes and fails auth. -->
    <link rel="icon" href="data:," />
    <title>每日看板</title>
    <script src="./src/main.tsx" type="module"></script>
  </head>
  <body>
    <div
      data-generated-space-root=""
    ></div>
  </body>
</html>
```

## `client/build.mjs`

<!-- FILE: client/build.mjs -->

```js
// Client bundle for the space.
//
// Bundling is owned by the SDK so every space produces an identical
// production-mode React bundle. See @hatch/space-sdk/build for the
// canonical Bun.build() configuration (entrypoint, outdir, NODE_ENV
// define, asset naming, tailwind plugin).

import { buildClient } from "@hatch/space-sdk/build";

await buildClient();
```

## `client/tsconfig.json`

<!-- FILE: client/tsconfig.json -->

```json
{
  "extends": "../tsconfig.base.json",
  "compilerOptions": {
    "lib": ["ES2022", "DOM"],
    "jsx": "react-jsx",
    "types": ["bun-types", "react", "react-dom"],
    "rootDir": "..",
    "tsBuildInfoFile": "./.tsbuildinfo.client",
    "paths": {
      "@space/server/*": ["../server/src/*"],
      "@space/privileged": ["../server/.generated/privileged.contract"]
    }
  },
  "include": ["src/**/*", "../server/src/**/*"]
}
```

## `client/src/main.tsx`

<!-- FILE: client/src/main.tsx -->

```tsx
import { spaceQueryClient } from "@hatch/space-sdk/client";
import { QueryClientProvider } from "@tanstack/react-query";
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { App } from "./App";
import "./theme.css";
// Before rendering: stamps the device target on <html> (see spaceTarget.ts).
import { spaceView } from "./spaceTarget";
import { Widget } from "./Widget";

const rootEl = document.querySelector<HTMLElement>("[data-generated-space-root]");
if (!rootEl) {
  throw new Error("missing generated space root element");
}

// If you edit this file: keep `<QueryClientProvider client={spaceQueryClient}>`
// wrapping the app (every space shares the SDK's QueryClient), and keep
// BOTH the `hatch-space-root` class AND the `data-hatch-space-root`
// attribute on the outer div. The SDK styles select on
// `.hatch-space-root[data-hatch-space-root]` to apply mobile safe-area
// insets (notches, gesture bars, etc.), correct viewport sizing, and the
// hosting header/chrome offsets — dropping either breaks layout silently.
//
// The host opens the widget with `#hatch_view=widget`; it renders in the same
// frame as the app, in place of it.
createRoot(rootEl).render(
  <StrictMode>
    <QueryClientProvider client={spaceQueryClient}>
      <div className="hatch-space-root" data-hatch-space-root>
        {spaceView === "widget" ? <Widget /> : <App />}
      </div>
    </QueryClientProvider>
  </StrictMode>,
);
```

## `client/src/App.tsx`

<!-- FILE: client/src/App.tsx -->

```tsx
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { useState, type ReactNode } from "react";
import {
Bar,
BarChart,
CartesianGrid,
Line,
LineChart,
ResponsiveContainer,
Tooltip,
XAxis,
YAxis,
} from "recharts";
import { api, type ApiResponse } from "./api";

type Dashboard = ApiResponse<typeof api, "getDashboard">;
type View = Dashboard["view"];

const NAVY = "#1e3a5f";
const DIM = "#5a7290";
const PLUM = "#8e4a6b";
const CARD = "rgba(255,255,255,0.55)";

function fmtAsOf(iso: string | null): string | null {
  if (!iso) return null;
  return new Intl.DateTimeFormat("zh-CN", {
    timeZone: "Asia/Shanghai",
    month: "numeric",
    day: "numeric",
    hour: "2-digit",
    minute: "2-digit",
    hour12: false,
  }).format(new Date(iso));
}

function dateLabel(date: string): string {
  const [, m = "", d = ""] = date.split("-");
  return `${Number(m)}月${Number(d)}日`;
}

function timeOf(dt: string): string {
  return dt.slice(11, 16);
}

function durLabel(sec: number | null): string {
  if (sec == null) return "暂无数据";
  const h = Math.floor(sec / 3600);
  const m = Math.round((sec % 3600) / 60);
  return h > 0 ? `${h}小时${m}分` : `${m}分钟`;
}

function SectionTitle({ children, right }: { children: string; right?: string }) {
  return (
    <div className="mt-7 mb-3 flex items-baseline justify-between">
      <h2 className="flex items-center gap-2 text-lg font-bold" style={{ color: NAVY }}>
        <span
          aria-hidden
          className="inline-block h-3 w-3 rounded-[3px]"
          style={{ background: "#e3b7cc" }}
        />
        {children}
      </h2>
      {right ? (
        <span className="text-sm" style={{ color: DIM }}>
          {right}
        </span>
      ) : null}
    </div>
  );
}

function shiftDateStr(date: string, days: number): string {
  const d = new Date(`${date}T12:00:00Z`);
  d.setUTCDate(d.getUTCDate() + days);
  return d.toISOString().slice(0, 10);
}

function shortDur(sec: number): string {
  const h = Math.floor(sec / 3600);
  const m = Math.round((sec % 3600) / 60);
  return h > 0 ? `${h}时${m}分` : `${m}分钟`;
}

// --- small inline SVG icons (stroke style, currentColor) ---

function Icon({ size = 15, children }: { size?: number; children: ReactNode }) {
  return (
    <svg
      width={size}
      height={size}
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      strokeWidth={1.9}
      strokeLinecap="round"
      strokeLinejoin="round"
      aria-hidden
      className="shrink-0"
    >
      {children}
    </svg>
  );
}

const MoonIcon = (
  <Icon size={15}>
    <path
      d="M20.2 13.6A8.6 8.6 0 1 1 10.4 3.8a7.2 7.2 0 0 0 9.8 9.8Z"
      fill="currentColor"
      stroke="none"
    />
  </Icon>
);

const FootIcon = (
  <Icon size={16}>
    <g fill="currentColor" stroke="none">
      <ellipse cx="11.5" cy="15.5" rx="4" ry="6" transform="rotate(-10 11.5 15.5)" />
      <circle cx="5.2" cy="8.2" r="1.7" />
      <circle cx="8.8" cy="6.2" r="1.9" />
      <circle cx="12.8" cy="5.8" r="1.8" />
      <circle cx="16.4" cy="7.2" r="1.5" />
    </g>
  </Icon>
);

const HeartIcon = (
  <Icon size={15}>
    <path
      d="M12 20.6C7.1 16.6 3.6 13.3 3.6 9.7 3.6 7.1 5.5 5.1 7.9 5.1c1.6 0 3.2.9 4.1 2.2.9-1.3 2.5-2.2 4.1-2.2 2.4 0 4.3 2 4.3 4.6 0 3.6-3.5 6.9-8.4 10.9Z"
      fill="currentColor"
      stroke="none"
    />
  </Icon>
);

const PinIcon = (
  <Icon size={14}>
    <path d="M12 21s-6.4-5.2-6.4-10.1A6.4 6.4 0 0 1 12 4.4a6.4 6.4 0 0 1 6.4 6.5C18.4 15.8 12 21 12 21Z" />
    <circle cx="12" cy="10.8" r="2.3" />
  </Icon>
);

const FlameIcon = (
  <Icon size={14}>
    <path d="M8.5 14.5A2.5 2.5 0 0 0 11 12c0-1.38-.5-2-1-3-1.07-2.14-.22-4.05 2-6 .5 2.5 2 4.9 4 6.5 2 1.6 3 3.5 3 5.5a7 7 0 1 1-14 0c0-1.15.43-2.29 1-3a2.5 2.5 0 0 0 2.5 2.5Z" />
  </Icon>
);

const ClockIcon = (
  <Icon size={14}>
    <circle cx="12" cy="12" r="8.6" />
    <path d="M12 7.4V12l3.2 2" />
  </Icon>
);

const DropIcon = (
  <Icon size={14}>
    <path
      d="M12 3.4c3 4.1 6 7.5 6 10.6a6 6 0 1 1-12 0c0-3.1 3-6.5 6-10.6Z"
      fill="currentColor"
      stroke="none"
      opacity={0.85}
    />
  </Icon>
);

const PulseIcon = (
  <Icon size={14}>
    <path d="M3 12h4.6l2.2-5.4 3.4 10 2.2-4.6H21" />
  </Icon>
);

function HealthCard({
  icon,
  iconColor,
  chipBg,
  label,
  dateLine,
  value,
  unit,
  children,
}: {
  icon: ReactNode;
  iconColor: string;
  chipBg: string;
  label: string;
  dateLine: ReactNode;
  value: string;
  unit?: string;
  children: ReactNode;
}) {
  return (
    <div
      className="flex min-w-0 flex-1 flex-col rounded-2xl px-2 py-3.5 backdrop-blur-sm min-[400px]:px-2.5"
      style={{ background: CARD }}
    >
      <div className="flex items-center gap-1 min-[400px]:gap-1.5">
        <span
          aria-hidden
          className="flex h-[22px] w-[22px] shrink-0 items-center justify-center rounded-full min-[400px]:h-6 min-[400px]:w-6"
          style={{ background: chipBg, color: iconColor }}
        >
          {icon}
        </span>
        <span className="text-xs font-semibold whitespace-nowrap min-[400px]:text-[13px]">
          {label}
        </span>
      </div>
      <div
        className="mt-1.5 min-h-4 text-[10px] leading-snug break-keep min-[400px]:text-[11px]"
        style={{ color: DIM }}
      >
        {dateLine}
      </div>
      <div className="mt-1 flex items-baseline gap-1 whitespace-nowrap">
        <span className="text-[22px] leading-none font-bold tracking-tight tabular-nums min-[400px]:text-[25px]">
          {value}
        </span>
        {unit ? (
          <span className="text-xs" style={{ color: DIM }}>
            {unit}
          </span>
        ) : null}
      </div>
      <div className="mt-auto pt-3">{children}</div>
    </div>
  );
}

function DetailRow({
  icon,
  iconColor,
  children,
}: {
  icon: ReactNode;
  iconColor: string;
  children: ReactNode;
}) {
  return (
    <div className="flex items-center gap-1.5 text-[11px] leading-snug tabular-nums min-[400px]:text-xs">
      <span aria-hidden className="flex shrink-0" style={{ color: iconColor }}>
        {icon}
      </span>
      <span className="min-w-0">{children}</span>
    </div>
  );
}

function Badge({ children, color, bg }: { children: ReactNode; color: string; bg: string }) {
  return (
    <span
      className="inline-block rounded-full px-2 py-0.5 text-[11px] font-semibold whitespace-nowrap tabular-nums"
      style={{ background: bg, color }}
    >
      {children}
    </span>
  );
}

function SleepTimeline({ sleep }: { sleep: NonNullable<View["sleep"]> }) {
  return (
    <div
      role="img"
      aria-label={`${timeOf(sleep.start)} 入睡，${timeOf(sleep.end)} 起床，共 ${shortDur(sleep.totalSec)}`}
    >
      <div className="flex items-center justify-between text-xs font-semibold tabular-nums">
        <span>{timeOf(sleep.start)}</span>
        <svg
          width="14"
          height="10"
          viewBox="0 0 14 10"
          fill="none"
          stroke={DIM}
          strokeWidth={1.6}
          strokeLinecap="round"
          strokeLinejoin="round"
          aria-hidden
        >
          <path d="M1.5 5h10M8.5 1.8 11.8 5l-3.3 3.2" />
        </svg>
        <span>{timeOf(sleep.end)}</span>
      </div>
      <div
        aria-hidden
        className="relative mt-1.5 h-2 rounded-full"
        style={{
          background: `linear-gradient(90deg,#3d5a80 0%,${PLUM} 55%,#e3b7cc 100%)`,
        }}
      >
        <span
          className="absolute top-1/2 left-0 h-3 w-3 -translate-y-1/2 rounded-full border-2 border-white"
          style={{ background: "#3d5a80" }}
        />
        <span
          className="absolute top-1/2 right-0 h-3 w-3 -translate-y-1/2 rounded-full border-2 border-white"
          style={{ background: "#e3b7cc" }}
        />
      </div>
      <div
        className="mt-1.5 flex items-center justify-between gap-1 text-[10px]"
        style={{ color: DIM }}
      >
        <span>入睡</span>
        <span className="tabular-nums">{shortDur(sleep.totalSec)}</span>
        <span>起床</span>
      </div>
    </div>
  );
}

function StepsProgress({ steps }: { steps: number }) {
  const REF = 8000;
  const scale = Math.max(REF, Math.ceil(steps * 1.12));
  const fillPct = Math.min((steps / scale) * 100, 100);
  const refPct = (REF / scale) * 100;
  const pct = Math.round((steps / REF) * 100);
  return (
    <div role="img" aria-label={`步数 ${steps}，参考线 ${REF} 步，达到 ${pct}%`}>
      <div
        className="flex items-center justify-between gap-1 text-[10px] whitespace-nowrap tabular-nums"
        style={{ color: DIM }}
      >
        <span>参考 {REF}</span>
        <span style={{ color: steps >= REF ? PLUM : DIM, fontWeight: 600 }}>{pct}%</span>
      </div>
      <div
        aria-hidden
        className="relative mt-1.5 h-2 rounded-full"
        style={{ background: "rgba(30,58,95,0.12)" }}
      >
        <div
          className="absolute inset-y-0 left-0 rounded-full"
          style={{ width: `${fillPct}%`, background: "#7ba7c9" }}
        />
        <div
          className="absolute -top-[3px] -bottom-[3px] w-[2px] rounded-full"
          style={{ left: `calc(${refPct}% - 1px)`, background: "rgba(30,58,95,0.65)" }}
        />
      </div>
    </div>
  );
}

function TrendCard({
  title,
  data,
  kind,
  color,
  unit,
  footer,
}: {
  title: string;
  data: { date: string; value: number | null }[];
  kind: "bar" | "line";
  color: string;
  unit: string;
  footer?: ReactNode;
}) {
  const chartData = data.map((d) => ({
    label: `${Number(d.date.slice(5, 7))}/${Number(d.date.slice(8, 10))}`,
    value: d.value,
  }));
  const hasAny = data.some((d) => d.value != null);
  return (
    <div
      className="min-w-0 flex-1 rounded-2xl px-3 pt-3 pb-1 backdrop-blur-sm"
      style={{ background: CARD }}
    >
      <div className="px-1 text-sm" style={{ color: DIM }}>
        {title}
      </div>
      {hasAny ? (
        <div className="h-[104px]">
          <ResponsiveContainer width="100%" height="100%">
            {kind === "bar" ? (
              <BarChart data={chartData} margin={{ top: 14, right: 2, bottom: 0, left: 2 }}>
                <CartesianGrid vertical={false} stroke="rgba(30,58,95,0.12)" />
                <XAxis
                  dataKey="label"
                  tick={{ fontSize: 10, fill: DIM }}
                  axisLine={false}
                  tickLine={false}
                  interval={0}
                />
                <YAxis hide domain={[0, "dataMax"]} />
                <Tooltip
                  formatter={(v: number) => [`${v} ${unit}`, title]}
                  contentStyle={{
                    borderRadius: 10,
                    border: "none",
                    fontSize: 12,
                    background: "rgba(255,255,255,0.95)",
                  }}
                />
                <Bar dataKey="value" fill={color} radius={[4, 4, 0, 0]} maxBarSize={22} />
              </BarChart>
            ) : (
              <LineChart data={chartData} margin={{ top: 14, right: 16, bottom: 0, left: 16 }}>
                <CartesianGrid vertical={false} stroke="rgba(30,58,95,0.12)" />
                <XAxis
                  dataKey="label"
                  tick={{ fontSize: 10, fill: DIM }}
                  axisLine={false}
                  tickLine={false}
                  interval={0}
                />
                <YAxis hide domain={["dataMin - 4", "dataMax + 4"]} />
                <Tooltip
                  formatter={(v: number) => [`${v} ${unit}`, title]}
                  contentStyle={{
                    borderRadius: 10,
                    border: "none",
                    fontSize: 12,
                    background: "rgba(255,255,255,0.95)",
                  }}
                />
                <Line
                  type="monotone"
                  dataKey="value"
                  stroke={color}
                  strokeWidth={2.5}
                  dot={{ r: 3, fill: color, strokeWidth: 0 }}
                  connectNulls={false}
                />
              </LineChart>
            )}
          </ResponsiveContainer>
        </div>
      ) : (
        <div
          className="flex h-[104px] items-center justify-center text-sm"
          style={{ color: DIM }}
        >
          暂无数据
        </div>
      )}
      {footer ? <div className="px-1 pt-1 pb-2">{footer}</div> : null}
    </div>
  );
}

function SleepAvgFooter({ avg }: { avg: NonNullable<View["sleepAvg"]> }) {
  const diff = Math.round((avg.hours - 7) * 10) / 10;
  const compare =
    diff < 0
      ? `比 7 小时参考少 ${Math.abs(diff)} 小时`
      : diff > 0
        ? `比 7 小时参考多 ${diff} 小时`
        : "刚好达到 7 小时参考";
  return (
    <div>
      <div className="text-[15px] tabular-nums">
        近 7 天平均睡{" "}
        <span className="font-bold" style={{ color: diff < 0 ? PLUM : NAVY }}>
          {avg.hours} 小时
        </span>
      </div>
      <div className="mt-0.5 text-xs tabular-nums" style={{ color: DIM }}>
        {compare} · 共 {avg.nights} 晚，截至 {dateLabel(avg.throughDate)}
      </div>
    </div>
  );
}

function SleepComposition({ sleep }: { sleep: NonNullable<View["sleep"]> }) {
  const parts = [
    { label: "深睡", sec: sleep.deepSec, color: "#3d5a80" },
    { label: "REM", sec: sleep.remSec, color: PLUM },
    { label: "核心", sec: sleep.coreSec, color: "#e3b7cc" },
  ];
  const total = parts.reduce((s, p) => s + (p.sec ?? 0), 0);
  return (
    <div
      className="rounded-2xl px-4 py-3.5 backdrop-blur-sm"
      style={{ background: CARD }}
    >
      <div className="text-sm" style={{ color: DIM }}>
        最近一晚睡眠构成（{dateLabel(sleep.end.slice(0, 10))}起床）
      </div>
      {total > 0 ? (
        <>
          <div className="mt-3 flex gap-1.5">
            {parts.map((p) => (
              <div
                key={p.label}
                className="h-4 rounded-full"
                style={{
                  background: p.color,
                  width: `${Math.max(((p.sec ?? 0) / total) * 100, 2)}%`,
                }}
              />
            ))}
          </div>
          <div className="mt-2.5 flex flex-wrap gap-x-4 gap-y-1 text-sm" style={{ color: NAVY }}>
            {parts.map((p) => (
              <span key={p.label} className="flex items-center gap-1.5">
                <span
                  aria-hidden
                  className="inline-block h-2.5 w-2.5 rounded-[3px]"
                  style={{ background: p.color }}
                />
                {p.label} {durLabel(p.sec)}
                {p.sec != null ? `（${Math.round((p.sec / total) * 100)}%）` : ""}
              </span>
            ))}
          </div>
          <div className="mt-1.5 text-xs" style={{ color: DIM }}>
            {sleep.efficiency != null ? `睡眠效率 ${sleep.efficiency}%` : ""}
            {sleep.awakenings != null ? ` · 醒来 ${Math.round(sleep.awakenings)} 次` : ""}
            {sleep.awakeSec != null && sleep.awakeSec > 0
              ? ` · 清醒 ${durLabel(sleep.awakeSec)}`
              : ""}
          </div>
        </>
      ) : (
        <div className="mt-2 text-sm" style={{ color: DIM }}>
          暂无数据
        </div>
      )}
    </div>
  );
}

type BriefingData = NonNullable<Dashboard["briefing"]>;

const STATUS_STYLE: Record<
  string,
  { color: string; bg: string; fallback: string }
> = {
  good: { color: "#2e7d5b", bg: "rgba(46,125,91,0.14)", fallback: "达标" },
  low: { color: "#96690f", bg: "rgba(232,184,92,0.28)", fallback: "偏低" },
  watch: { color: "#b03a5b", bg: "rgba(227,140,170,0.30)", fallback: "留意" },
  neutral: { color: DIM, bg: "rgba(90,114,144,0.14)", fallback: "" },
};

function metricVisual(label: string): { icon: ReactNode; color: string; chipBg: string } {
  if (label.includes("步")) return { icon: FootIcon, color: "#5b8db8", chipBg: "rgba(91,141,184,0.18)" };
  if (label.includes("心率")) return { icon: HeartIcon, color: "#c25e7e", chipBg: "rgba(227,167,190,0.35)" };
  if (label.includes("效率")) return { icon: PulseIcon, color: PLUM, chipBg: "rgba(227,183,204,0.40)" };
  if (label.includes("睡")) return { icon: MoonIcon, color: "#3d5a80", chipBg: "rgba(61,90,128,0.16)" };
  return { icon: ClockIcon, color: "#5b8db8", chipBg: "rgba(91,141,184,0.18)" };
}

// Old long-text notes become one-line points so nothing renders as a wall.
function splitPoints(note: string): string[] {
  return note
    .split(/[。；;\n]+/)
    .map((s) => s.trim().replace(/^[·\-、\s]+/, ""))
    .filter((s) => s.length > 0)
    .slice(0, 5);
}

function suggestionCards(b: BriefingData): { title: string; detail: string }[] {
  if (b.suggestionItems && b.suggestionItems.length > 0) return b.suggestionItems;
  return b.suggestions.map((s) => {
    const m = s.match(/^([^：:]{2,16})[：:]\s*(.+)$/);
    return m ? { title: m[1] ?? s, detail: m[2] ?? "" } : { title: "", detail: s };
  });
}

function PointsBlock({
  icon,
  iconColor,
  title,
  points,
}: {
  icon: ReactNode;
  iconColor: string;
  title: string;
  points: string[];
}) {
  if (points.length === 0) return null;
  return (
    <div className="mt-4">
      <div className="flex items-center gap-1.5 text-sm font-bold">
        <span aria-hidden className="flex" style={{ color: iconColor }}>
          {icon}
        </span>
        {title}
      </div>
      <ul className="mt-2 flex flex-col gap-1.5">
        {points.map((p) => (
          <li
            key={p}
            className="flex items-start gap-2 rounded-xl px-3 py-2 text-[14.5px] leading-snug"
            style={{ background: "rgba(255,255,255,0.42)" }}
          >
            <span
              aria-hidden
              className="mt-[7px] h-1.5 w-1.5 shrink-0 rounded-full"
              style={{ background: iconColor }}
            />
            <span>{p}</span>
          </li>
        ))}
      </ul>
    </div>
  );
}

function BriefingSection({ briefing }: { briefing: Dashboard["briefing"] }) {
  const [expanded, setExpanded] = useState(true);
  return (
    <>
      <SectionTitle right={briefing ? dateLabel(briefing.date) : undefined}>
        健康简报
      </SectionTitle>
      {briefing ? (
        <div
          className="rounded-2xl px-4 py-4 backdrop-blur-sm"
          style={{ background: CARD }}
        >
          <button
            type="button"
            aria-expanded={expanded}
            aria-label={expanded ? "收起健康简报" : "展开健康简报"}
            onClick={() => setExpanded((v) => !v)}
            className="flex w-full items-start justify-between gap-3 text-left"
          >
            <span className="min-w-0">
              <span
                className="inline-block rounded-full px-2 py-0.5 text-[11px] font-bold tabular-nums"
                style={{ background: "rgba(227,183,204,0.45)", color: PLUM }}
              >
                {dateLabel(briefing.date)}简报
              </span>
              <span className="mt-1.5 block text-[17px] leading-snug font-bold">
                {briefing.summary}
              </span>
            </span>
            <svg
              width="16"
              height="16"
              viewBox="0 0 24 24"
              fill="none"
              stroke={DIM}
              strokeWidth={2.2}
              strokeLinecap="round"
              strokeLinejoin="round"
              aria-hidden
              className="mt-1 shrink-0 transition-transform"
              style={{ transform: expanded ? "rotate(180deg)" : undefined }}
            >
              <path d="m5 9 7 7 7-7" />
            </svg>
          </button>
          {expanded ? (
            <div className="mt-3">
              {briefing.metrics && briefing.metrics.length > 0 ? (
                <div className="grid grid-cols-2 gap-2 min-[560px]:grid-cols-4">
                  {briefing.metrics.map((m) => {
                    const v = metricVisual(m.label);
                    const st = STATUS_STYLE[m.status] ?? {
                      color: DIM,
                      bg: "rgba(90,114,144,0.14)",
                      fallback: "",
                    };
                    const pill = m.statusLabel ?? st.fallback;
                    return (
                      <div
                        key={m.label}
                        className="rounded-xl px-3 py-2.5"
                        style={{ background: "rgba(255,255,255,0.5)" }}
                      >
                        <div className="flex items-center gap-1.5">
                          <span
                            aria-hidden
                            className="flex h-5 w-5 shrink-0 items-center justify-center rounded-full"
                            style={{ background: v.chipBg, color: v.color }}
                          >
                            {v.icon}
                          </span>
                          <span className="text-xs font-semibold whitespace-nowrap">
                            {m.label}
                          </span>
                          {pill ? (
                            <span
                              className="ml-auto rounded-full px-1.5 py-px text-[10.5px] font-bold whitespace-nowrap"
                              style={{ background: st.bg, color: st.color }}
                            >
                              {pill}
                            </span>
                          ) : null}
                        </div>
                        <div className="mt-1.5 flex items-baseline gap-1 whitespace-nowrap">
                          <span className="text-[21px] leading-none font-bold tracking-tight tabular-nums">
                            {m.value}
                          </span>
                          {m.unit ? (
                            <span className="text-[11px]" style={{ color: DIM }}>
                              {m.unit}
                            </span>
                          ) : null}
                        </div>
                        {m.hint ? (
                          <div
                            className="mt-1 text-[11px] leading-snug"
                            style={{ color: DIM }}
                          >
                            {m.hint}
                          </div>
                        ) : null}
                      </div>
                    );
                  })}
                </div>
              ) : null}
              {briefing.alert ? (
                <div
                  className="mt-3 flex items-start gap-2.5 rounded-xl px-3.5 py-3"
                  style={{ background: "rgba(255,238,232,0.85)" }}
                >
                  <span
                    aria-hidden
                    className="flex h-6 w-6 shrink-0 items-center justify-center rounded-full text-[13px] font-bold text-white"
                    style={{ background: "#c2516b" }}
                  >
                    !
                  </span>
                  <p
                    className="text-[14.5px] leading-snug font-semibold"
                    style={{ color: "#8e3550" }}
                  >
                    {briefing.alert}
                  </p>
                </div>
              ) : null}
              <PointsBlock
                icon={FootIcon}
                iconColor="#5b8db8"
                title="活动"
                points={
                  briefing.activityPoints && briefing.activityPoints.length > 0
                    ? briefing.activityPoints
                    : splitPoints(briefing.activityNote)
                }
              />
              <PointsBlock
                icon={MoonIcon}
                iconColor="#3d5a80"
                title="睡眠"
                points={
                  briefing.sleepPoints && briefing.sleepPoints.length > 0
                    ? briefing.sleepPoints
                    : splitPoints(briefing.sleepNote)
                }
              />
              {suggestionCards(briefing).length > 0 ? (
                <div className="mt-4">
                  <div className="text-sm font-bold">建议</div>
                  <ol className="mt-2 flex flex-col gap-1.5">
                    {suggestionCards(briefing).map((s, i) => (
                      <li
                        key={`${s.title}-${s.detail}`}
                        className="flex items-start gap-2.5 rounded-xl px-3 py-2.5"
                        style={{ background: "rgba(255,255,255,0.5)" }}
                      >
                        <span
                          aria-hidden
                          className="flex h-5 w-5 shrink-0 translate-y-0.5 items-center justify-center rounded-full text-[11px] font-bold text-white tabular-nums"
                          style={{ background: PLUM }}
                        >
                          {i + 1}
                        </span>
                        <span className="min-w-0 text-[14.5px] leading-snug">
                          {s.title ? (
                            <span className="font-bold">{s.title}：</span>
                          ) : null}
                          <span>{s.detail}</span>
                        </span>
                      </li>
                    ))}
                  </ol>
                </div>
              ) : null}
            </div>
          ) : null}
        </div>
      ) : (
        <div
          className="rounded-2xl px-4 py-6 text-center text-sm backdrop-blur-sm"
          style={{ background: CARD, color: DIM }}
        >
          健康简报还没生成，更新后会出现在这里。
        </div>
      )}
    </>
  );
}

export function App() {
  const queryClient = useQueryClient();
  const [syncNote, setSyncNote] = useState<string | null>(null);

  const dash = useQuery({
    queryKey: ["dashboard"],
    queryFn: () => api.getDashboard({}),
    refetchInterval: (q) =>
      q.state.data?.healthStatus.running || q.state.data?.weatherStatus.running
        ? 4000
        : false,
  });

  const sync = useMutation({
    mutationFn: () => api.refreshDashboard({}),
    onSuccess: (r) => {
      setSyncNote(
        r.weatherError
          ? `天气没拉到（${r.weatherError}），健康数据正在同步…`
          : "正在重新拉取健康数据，稍等几秒自动更新",
      );
      void queryClient.invalidateQueries({ queryKey: ["dashboard"] });
    },
    onError: (e) => setSyncNote(`同步没成功：${e.message}`),
  });

  if (dash.isPending) {
    return (
      <div
        className="flex min-h-full items-center justify-center px-6 py-24 text-base"
        style={{
          background: "linear-gradient(180deg,#a8c8e0 0%,#f3d9e2 55%,#fdf6ec 100%)",
          color: NAVY,
        }}
      >
        正在打开今日简报…
      </div>
    );
  }
  if (dash.isError || !dash.data) {
    return (
      <div
        className="px-6 py-24 text-center"
        style={{
          background: "linear-gradient(180deg,#a8c8e0 0%,#f3d9e2 55%,#fdf6ec 100%)",
          color: NAVY,
        }}
      >
        <p className="text-base">看板没打开，{dash.error?.message ?? "请稍后再试"}</p>
        <button
          type="button"
          onClick={() => void dash.refetch()}
          className="mt-4 rounded-full px-5 py-2.5 text-sm font-semibold text-white"
          style={{ background: NAVY }}
        >
          重新加载
        </button>
      </div>
    );
  }

  const { view, briefing, healthAsOf, weatherAsOf, healthStatus } = dash.data;
  const [year = "", month = "", day = ""] = view.date.split("-");
  const syncing = sync.isPending || healthStatus.running;
  const updatedLabel = fmtAsOf(healthAsOf) ?? fmtAsOf(weatherAsOf);
  const hasHealth = view.sleep != null || view.activity != null || view.heart != null;

  const yesterdayStr = shiftDateStr(view.date, -1);
  const sleepEndDate = view.sleep?.end.slice(0, 10) ?? null;
  const sleepLabel = !view.sleep
    ? "睡眠"
    : sleepEndDate === view.date
      ? "昨夜睡眠"
      : sleepEndDate === yesterdayStr
        ? "前晚睡眠"
        : "睡眠";
  const sleepDateLine = (() => {
    if (!view.sleep) return "暂无数据";
    const startDate = view.sleep.start.slice(0, 10);
    const endDate = view.sleep.end.slice(0, 10);
    if (startDate === endDate) return dateLabel(endDate);
    const [, sm = "", sd = ""] = startDate.split("-");
    const [, em = "", ed = ""] = endDate.split("-");
    return sm === em
      ? `${Number(sm)}月${Number(sd)}–${Number(ed)}日`
      : `${dateLabel(startDate)}–${dateLabel(endDate)}`;
  })();

  const w = view.weather;

  return (
    <div
      className="min-h-full"
      style={{
        background:
          "linear-gradient(180deg,#9fc3de 0%,#c3d4e8 30%,#f3d9e2 62%,#fdf6ec 100%)",
        color: NAVY,
        fontFamily:
          "-apple-system, BlinkMacSystemFont, 'PingFang SC', 'Microsoft YaHei', sans-serif",
      }}
    >
      <main className="mx-auto w-full max-w-2xl px-4 pt-6 pb-10 min-[400px]:px-5">
        {/* 今日简报 */}
        <div className="flex items-baseline justify-between">
          <span className="text-base" style={{ color: DIM }}>
            今日简报
          </span>
          <span className="text-base" style={{ color: DIM }}>
            {year} 年
          </span>
        </div>
        <div className="mt-2 flex items-end gap-3">
          <span
            className="text-[76px] leading-[0.95] font-bold tracking-tight tabular-nums"
            style={{ color: NAVY }}
          >
            {day}
          </span>
          <div className="pb-1.5">
            <div className="text-xl" style={{ color: DIM }}>
              / {Number(month)} 月
            </div>
            <div className="text-xl font-semibold">{view.weekday}</div>
            {view.lunar ? (
              <div className="mt-0.5 text-sm" style={{ color: DIM }}>
                {view.lunar}
              </div>
            ) : null}
          </div>
        </div>
        {view.specialDays.length > 0 || view.dayKind || view.tomorrowNote ? (
          <div className="mt-3 flex flex-wrap items-center gap-1.5">
            {view.specialDays.map((label) => (
              <span
                key={label}
                className="rounded-full px-2.5 py-1 text-sm font-semibold"
                style={{ background: "rgba(142,74,107,0.16)", color: PLUM }}
              >
                {label}
              </span>
            ))}
            {view.dayKind ? (
              <span
                className="rounded-full px-2.5 py-1 text-sm font-semibold"
                style={
                  view.dayKind === "假期"
                    ? { background: "rgba(61,90,128,0.16)", color: "#3d5a80" }
                    : { background: "rgba(192,122,74,0.2)", color: "#8a5a1e" }
                }
              >
                {view.dayKind}
              </span>
            ) : null}
            {view.tomorrowNote ? (
              <span className="text-sm" style={{ color: DIM }}>
                {view.tomorrowNote}
              </span>
            ) : null}
          </div>
        ) : null}
        {view.summary ? (
          <p className="mt-4 text-[17px] leading-relaxed">{view.summary}</p>
        ) : (
          <p className="mt-4 text-[17px] leading-relaxed" style={{ color: DIM }}>
            数据还没同步过来，点下面「同步」拉一次看看。
          </p>
        )}

        {/* 同步行 */}
        <div className="mt-4 flex flex-wrap items-center gap-3">
          <button
            type="button"
            aria-label="同步数据"
            disabled={syncing}
            onClick={() => sync.mutate()}
            className="rounded-full px-5 py-2.5 text-sm font-semibold text-white disabled:opacity-60"
            style={{ background: NAVY, minHeight: 40 }}
          >
            {syncing ? "同步中…" : "同步"}
          </button>
          <span className="text-sm" style={{ color: DIM }}>
            {syncNote ??
              (healthStatus.running
                ? "健康数据同步中…"
                : updatedLabel
                  ? `数据更新于 ${updatedLabel}`
                  : "尚未同步")}
          </span>
        </div>
        {healthStatus.error && !healthStatus.running ? (
          <p className="mt-2 text-sm" style={{ color: PLUM }}>
            上次健康数据同步没成功：{healthStatus.error}（显示的是之前的数据）
          </p>
        ) : null}
        {view.partialNotes.map((note) => (
          <p
            key={note}
            className="mt-2 rounded-xl px-3.5 py-2.5 text-sm leading-relaxed"
            style={{ background: "rgba(255,255,255,0.45)", color: PLUM }}
          >
            ⚠️ {note}
          </p>
        ))}

        {/* 健康 */}
        <SectionTitle right="Apple Health">健康</SectionTitle>
        {hasHealth ? (
          <>
            <div className="flex gap-2">
              <HealthCard
                icon={MoonIcon}
                iconColor="#3d5a80"
                chipBg="rgba(61,90,128,0.14)"
                label={sleepLabel}
                dateLine={sleepDateLine}
                value={view.sleep ? String(view.sleep.hours) : "—"}
                unit={view.sleep ? "小时" : undefined}
              >
                {view.sleep ? (
                  <>
                    <div className="flex flex-col items-start gap-1.5">
                      {view.sleep.qualityScore != null ? (
                        <Badge color={PLUM} bg="rgba(142,74,107,0.12)">
                          质量 {Math.round(view.sleep.qualityScore)}
                        </Badge>
                      ) : null}
                      {view.sleep.efficiency != null ? (
                        <Badge color="#3d5a80" bg="rgba(61,90,128,0.12)">
                          效率 {Math.round(view.sleep.efficiency)}%
                        </Badge>
                      ) : null}
                    </div>
                    <div className="mt-3">
                      <SleepTimeline sleep={view.sleep} />
                    </div>
                  </>
                ) : (
                  <div className="text-xs" style={{ color: DIM }}>
                    暂无数据
                  </div>
                )}
              </HealthCard>

              <HealthCard
                icon={FootIcon}
                iconColor="#5b8db8"
                chipBg="rgba(123,167,201,0.2)"
                label={view.activity?.isYesterday ? "昨日步数" : "步数"}
                dateLine={
                  view.activity ? (
                    <>
                      {dateLabel(view.activity.date)}
                      {view.activity.partial ? (
                        <span style={{ color: PLUM }}>·阶段值</span>
                      ) : null}
                    </>
                  ) : (
                    "暂无数据"
                  )
                }
                value={
                  view.activity?.steps != null ? String(view.activity.steps) : "—"
                }
                unit={view.activity?.steps != null ? "步" : undefined}
              >
                {view.activity ? (
                  <>
                    {view.activity.steps != null ? (
                      <StepsProgress steps={view.activity.steps} />
                    ) : null}
                    <div className="mt-3 flex flex-col gap-1.5">
                      <DetailRow icon={PinIcon} iconColor="#5b8db8">
                        {view.activity.distanceKm != null
                          ? `${view.activity.distanceKm} 公里`
                          : "— 公里"}
                      </DetailRow>
                      <DetailRow icon={FlameIcon} iconColor="#c07a4a">
                        {view.activity.activeKcal != null
                          ? `${view.activity.activeKcal} 千卡`
                          : "— 千卡"}
                      </DetailRow>
                      {view.activity.todaySteps != null ? (
                        <div>
                          <DetailRow icon={ClockIcon} iconColor={DIM}>
                            今日 {view.activity.todaySteps} 步
                          </DetailRow>
                          <div
                            className="mt-0.5 pl-5 text-[10px]"
                            style={{ color: PLUM }}
                          >
                            阶段值
                          </div>
                        </div>
                      ) : null}
                    </div>
                  </>
                ) : (
                  <div className="text-xs" style={{ color: DIM }}>
                    暂无数据
                  </div>
                )}
              </HealthCard>

              <HealthCard
                icon={HeartIcon}
                iconColor={PLUM}
                chipBg="rgba(142,74,107,0.12)"
                label="静息心率"
                dateLine={
                  view.heart
                    ? view.heart.isYesterday
                      ? `昨日·${dateLabel(view.heart.date)}`
                      : dateLabel(view.heart.date)
                    : "暂无数据"
                }
                value={view.heart?.restingHr != null ? String(view.heart.restingHr) : "—"}
                unit={view.heart?.restingHr != null ? "次/分" : undefined}
              >
                {view.heart ? (
                  <>
                    <div className="flex flex-col gap-1.5">
                      <div>
                        <DetailRow icon={DropIcon} iconColor="#5b8db8">
                          {view.heart.oxygenPct != null
                            ? `血氧 ${view.heart.oxygenPct}%`
                            : "血氧 —"}
                        </DetailRow>
                        {view.heart.oxygenDate &&
                        view.heart.oxygenDate !== view.heart.date ? (
                          <div
                            className="mt-0.5 pl-5 text-[10px]"
                            style={{ color: DIM }}
                          >
                            {dateLabel(view.heart.oxygenDate)}
                          </div>
                        ) : null}
                      </div>
                      <DetailRow icon={PulseIcon} iconColor={PLUM}>
                        {view.heart.hrAvg != null ? `平均 ${view.heart.hrAvg}` : "平均 —"}
                      </DetailRow>
                    </div>
                    <svg
                      viewBox="0 0 100 24"
                      preserveAspectRatio="none"
                      aria-hidden
                      className="mt-3 h-6 w-full"
                      style={{ color: PLUM, opacity: 0.5 }}
                    >
                      <path
                        d="M0 12h22l5-8 7 16 5-8h18l5-8 7 16 5-8h26"
                        fill="none"
                        stroke="currentColor"
                        strokeWidth={2}
                        strokeLinecap="round"
                        strokeLinejoin="round"
                        vectorEffect="non-scaling-stroke"
                      />
                    </svg>
                  </>
                ) : (
                  <div className="text-xs" style={{ color: DIM }}>
                    暂无数据
                  </div>
                )}
              </HealthCard>
            </div>

            {briefing?.alert ? (
              <button
                type="button"
                aria-label="查看健康简报异常提醒详情"
                onClick={() =>
                  document
                    .getElementById("health-briefing")
                    ?.scrollIntoView({ behavior: "smooth", block: "start" })
                }
                className="mt-2.5 flex w-full items-center justify-between gap-3 rounded-2xl px-4 py-3 text-left backdrop-blur-sm"
                style={{ background: "rgba(255,244,230,0.85)" }}
              >
                <span className="text-[15px] leading-relaxed font-semibold" style={{ color: PLUM }}>
                  ⚠️ 健康简报有异常提醒
                </span>
                <span className="shrink-0 text-sm font-semibold" style={{ color: PLUM }}>
                  看详情 ↓
                </span>
              </button>
            ) : null}

            {view.anomalies.length > 0 ? (
              <div
                className="mt-2.5 rounded-2xl px-4 py-3.5 backdrop-blur-sm"
                style={{ background: "rgba(255,244,230,0.75)" }}
              >
                <div className="text-sm font-bold" style={{ color: PLUM }}>
                  ⚠️ 和平时不太一样
                </div>
                {view.anomalies.map((a) => (
                  <p key={a.label} className="mt-1 text-[15px] leading-relaxed">
                    {a.text}
                  </p>
                ))}
              </div>
            ) : null}

            {view.mainWorkouts.length > 0 ? (
              <div
                className="mt-2.5 rounded-2xl px-4 py-3.5 backdrop-blur-sm"
                style={{ background: CARD }}
              >
                <div className="text-sm" style={{ color: DIM }}>
                  {view.mainWorkoutsDate === view.date
                    ? "今天的运动"
                    : `${view.mainWorkoutsDate ? dateLabel(view.mainWorkoutsDate) : ""}的运动`}
                </div>
                {view.mainWorkouts.map((wk) => (
                  <div
                    key={wk.start}
                    className="mt-1.5 flex flex-wrap items-baseline gap-x-3 gap-y-1"
                  >
                    <span className="text-lg font-bold">{wk.typeLabel}</span>
                    <span className="text-sm" style={{ color: DIM }}>
                      {timeOf(wk.start)}
                    </span>
                    <span className="text-sm tabular-nums">
                      {[
                        wk.distanceKm != null ? `${wk.distanceKm} 公里` : null,
                        wk.durationMin != null ? `${wk.durationMin} 分钟` : null,
                        wk.hrAvg != null ? `平均心率 ${wk.hrAvg}` : null,
                        wk.energyKcal != null ? `${wk.energyKcal} 千卡` : null,
                      ]
                        .filter(Boolean)
                        .join(" · ")}
                    </span>
                  </div>
                ))}
              </div>
            ) : null}

            <div className="mt-2.5 flex flex-col gap-2.5 sm:flex-row">
              <TrendCard
                title="近 7 天睡眠时长（小时）"
                data={view.trends.sleepHours}
                kind="bar"
                color="#7ba7c9"
                unit="小时"
                footer={
                  view.sleepAvg ? <SleepAvgFooter avg={view.sleepAvg} /> : undefined
                }
              />
              <TrendCard
                title="近 7 天步数"
                data={view.trends.steps}
                kind="bar"
                color="#a8c8e0"
                unit="步"
              />
            </div>
            <div className="mt-2.5 flex">
              <TrendCard
                title="近 7 天静息心率（次/分）"
                data={view.trends.restingHr}
                kind="line"
                color={PLUM}
                unit="次/分"
              />
            </div>

            {view.sleep ? (
              <div className="mt-2.5">
                <SleepComposition sleep={view.sleep} />
              </div>
            ) : null}

            {view.moreTiles.length > 0 ? (
              <>
                <SectionTitle>更多健康数据</SectionTitle>
                <div className="grid grid-cols-3 gap-2.5">
                  {view.moreTiles.map((t) => (
                    <div
                      key={t.label}
                      className="rounded-2xl px-3 py-3 backdrop-blur-sm"
                      style={{ background: CARD }}
                    >
                      <div className="text-[15px] font-bold tabular-nums">{t.value}</div>
                      <div className="mt-1 text-xs" style={{ color: DIM }}>
                        {t.label} · {t.dateLabel}
                      </div>
                    </div>
                  ))}
                </div>
              </>
            ) : null}

            {view.latestWorkout && view.mainWorkouts.length === 0 ? (
              <div
                className="mt-2.5 rounded-2xl px-4 py-3.5 backdrop-blur-sm"
                style={{ background: CARD }}
              >
                <div className="text-sm" style={{ color: DIM }}>
                  最近一次运动
                </div>
                <div className="mt-1.5 flex flex-wrap items-baseline gap-x-3 gap-y-1">
                  <span className="text-lg font-bold">{view.latestWorkout.typeLabel}</span>
                  <span className="text-sm" style={{ color: DIM }}>
                    {dateLabel(view.latestWorkout.start.slice(0, 10))}{" "}
                    {timeOf(view.latestWorkout.start)}
                  </span>
                  <span className="text-sm tabular-nums">
                    {[
                      view.latestWorkout.distanceKm != null
                        ? `${view.latestWorkout.distanceKm} 公里`
                        : null,
                      view.latestWorkout.durationMin != null
                        ? `${view.latestWorkout.durationMin} 分钟`
                        : null,
                      view.latestWorkout.hrAvg != null
                        ? `平均心率 ${view.latestWorkout.hrAvg}`
                        : null,
                      view.latestWorkout.energyKcal != null
                        ? `${view.latestWorkout.energyKcal} 千卡`
                        : null,
                    ]
                      .filter(Boolean)
                      .join(" · ")}
                  </span>
                </div>
              </div>
            ) : null}
          </>
        ) : (
          <div
            className="rounded-2xl px-4 py-6 text-center text-sm backdrop-blur-sm"
            style={{ background: CARD, color: DIM }}
          >
            健康数据暂无数据，点上方「同步」重新拉取。
          </div>
        )}

        {/* 健康简报（每晚更新，替代长文本推送）：放在健康数据下面、天气上面 */}
        <div id="health-briefing" className="scroll-mt-4">
          <BriefingSection briefing={briefing} />
        </div>

        {/* 天气 */}
        <SectionTitle right="示例城市">天气</SectionTitle>
        {w ? (
          <div
            className="rounded-2xl px-4 py-4 backdrop-blur-sm"
            style={{ background: CARD }}
          >
            <p className="text-[16px] leading-relaxed">
              今天{w.today.word ?? ""}
              {w.today.high != null && w.today.low != null ? (
                <>
                  ，
                  <span className="font-bold" style={{ color: PLUM }}>
                    {w.today.high}°C / {w.today.low}°C
                  </span>
                </>
              ) : null}
              {w.today.wind ? `，${w.today.wind}` : ""}
              {w.today.feelsLow != null
                ? `，早晚体感约 ${w.today.feelsLow}°C`
                : ""}
              {w.today.precipChance != null
                ? `，降雨概率约 ${w.today.precipChance}%`
                : ""}
              。
              {w.tomorrow
                ? `明天${w.tomorrow.word ?? ""}，${w.tomorrow.high ?? "—"}°C / ${w.tomorrow.low ?? "—"}°C${
                    w.tomorrow.precipChance != null
                      ? `，降雨概率约 ${w.tomorrow.precipChance}%`
                      : ""
                  }。`
                : ""}
            </p>
            <p className="mt-2 text-sm" style={{ color: DIM }}>
              现在 {w.currentTemp ?? "—"}°C
              {w.currentWord ? ` · ${w.currentWord}` : ""}
              {w.currentFeels != null ? ` · 体感 ${w.currentFeels}°C` : ""}
              {w.humidity != null ? ` · 湿度 ${w.humidity}%` : ""}
              {w.wind ? ` · ${w.wind}` : ""}
            </p>
            {w.clothing ? (
              <>
                <span
                  className="mt-4 inline-block rounded-lg px-2.5 py-1 text-sm font-semibold"
                  style={{ background: "rgba(168,200,224,0.5)", color: NAVY }}
                >
                  穿衣
                </span>
                <p className="mt-2 text-[16px] leading-relaxed">{w.clothing}</p>
              </>
            ) : null}
          </div>
        ) : (
          <div
            className="rounded-2xl px-4 py-6 text-center text-sm backdrop-blur-sm"
            style={{ background: CARD, color: DIM }}
          >
            天气暂无数据，点上方「同步」重新拉取。
          </div>
        )}

        <p className="mt-6 text-xs" style={{ color: DIM }}>
          健康数据来自 Apple Health，天气来自 Open-Meteo（示例城市）。每天 00:00 自动刷新，也可以随时点「同步」。
        </p>
      </main>
    </div>
  );
}
```

## `client/src/Widget.tsx`

<!-- FILE: client/src/Widget.tsx -->

```tsx
import { useQuery } from "@tanstack/react-query";
import { api } from "./api";
import { widgetId } from "./spaceTarget";
import { Glance, WidgetFrame } from "./widget-kit";

export function Widget() {
  const dash = useQuery({
    queryKey: ["dashboard"],
    queryFn: () => api.getDashboard({}),
  });
  const view = dash.data?.view;
  const rows = view
    ? [
        view.activity?.steps != null
          ? {
              id: "steps",
              title: `${view.activity.isYesterday ? "昨日" : "最近"}步数`,
              detail: `${view.activity.steps} 步`,
            }
          : null,
        view.heart?.restingHr != null
          ? { id: "hr", title: "静息心率", detail: `${view.heart.restingHr} 次/分` }
          : null,
        view.weather?.today.high != null
          ? {
              id: "weather",
              title: `示例城市今天${view.weather.today.word ?? ""}`,
              detail: `${view.weather.today.high}° / ${view.weather.today.low ?? "—"}°`,
            }
          : null,
      ].filter((r): r is NonNullable<typeof r> => r != null)
    : [];

  return (
    <WidgetFrame>
      <div data-widget={widgetId ?? "default"} style={{ display: "contents" }}>
        <Glance
          label="最近一晚睡眠"
          value={view?.sleep ? `${view.sleep.hours} 小时` : "—"}
          caption={
            view?.sleep?.qualityScore != null
              ? `质量分 ${Math.round(view.sleep.qualityScore)}`
              : dash.isPending
                ? "加载中"
                : "暂无数据，打开看板同步"
          }
          rows={rows}
        />
      </div>
    </WidgetFrame>
  );
}
```

## `client/src/api.ts`

<!-- FILE: client/src/api.ts -->

```ts
// Typed RPC client. Types come straight from `server/src/actions.ts` — no
// codegen. `createActionClient` returns a proxy that POSTs `{action, args}`
// to `./actions` and returns the typed response.
//
// `import type { Actions }` is type-only by design: the client bundle never
// pulls in any server runtime (bun:sqlite, file APIs, etc.). With
// `verbatimModuleSyntax: true`, dropping `type` is a compile error.

import type { Actions } from "../../server/src/actions";
import { createActionClient } from "@hatch/space-sdk/client";

export const api = createActionClient<typeof Actions>();

// Re-exported for convenience so client code can do
//
//     import { api, type ApiResponse } from "./api";
//     type Article = ApiResponse<typeof api, "listArticles">["articles"][number];
//
// They are also available directly from "@hatch/space-sdk/client".
export type { ApiRequest, ApiResponse } from "@hatch/space-sdk/client";
```

## `client/src/spaceTarget.ts`

<!-- FILE: client/src/spaceTarget.ts -->

```ts
// Which device target the host opened this page for. Hosts pass it in the
// URL fragment, beside `hatch_theme`:
//
//   #hatch_target=tv                      the app, adjusted for a TV
//   #hatch_target=charm                   the app, adjusted for a Muse Charm
//   #hatch_view=widget&hatch_widget=today&hatch_instance=a1&hatch_size=small
//                                         one placed widget instead of the app
//
// No value means the ordinary responsive app on a phone or desktop, which the
// app's breakpoints already handle.
//
// `main.tsx` imports this module before rendering, so the values are also on
// <html> as `data-hatch-target`, `data-hatch-view`, and `data-hatch-size` for
// CSS, e.g. a Tailwind variant in your stylesheet:
//
//   @custom-variant tv (&:where([data-hatch-target="tv"], [data-hatch-target="tv"] *));
//   @custom-variant charm (&:where([data-hatch-target="charm"], [data-hatch-target="charm"] *));

export type SpaceTarget = "tv" | "charm";
export type SpaceView = "app" | "widget";
// Approximate boxes: small ≈168×168, medium ≈360×168, large ≈360×360, and the
// watch sizes ≈ small, fullscreen. Real hosts vary, and some never send
// `small`, so a kit widget takes its size from the box it is drawn in
// (`useWidgetSize` in ./widget-kit), not from this value.
export type WidgetSize = "small" | "medium" | "large" | "watch" | "watch_round";

const WIDGET_SIZES: readonly WidgetSize[] = ["small", "medium", "large", "watch", "watch_round"];

const params = new URLSearchParams(window.location.hash.slice(1));

const SPACE_TARGETS: readonly SpaceTarget[] = ["tv", "charm"];
const hostTarget = params.get("hatch_target");

export const spaceTarget: SpaceTarget | null = SPACE_TARGETS.find((target) => target === hostTarget) ?? null;

export const spaceView: SpaceView = params.get("hatch_view") === "widget" ? "widget" : "app";

// Which of the widgets declared in space.json (`widgets[].id`) to draw;
// "default" when the artifact declares none.
export const widgetId: string | null =
  spaceView === "widget" ? (params.get("hatch_widget") ?? "default") : null;

// The host's id for this placement. The same widget can be placed several
// times with different content: key per-placement settings by this id.
export const widgetInstance: string | null =
  spaceView === "widget" ? params.get("hatch_instance") : null;

export const widgetSize: WidgetSize | null =
  spaceView === "widget"
    ? (WIDGET_SIZES.find((size) => size === params.get("hatch_size")) ?? "small")
    : null;

const root = document.documentElement;
if (spaceTarget) root.dataset.hatchTarget = spaceTarget;
root.dataset.hatchView = spaceView;
if (widgetId) root.dataset.hatchWidget = widgetId;
if (widgetSize) root.dataset.hatchSize = widgetSize;

// The host paints a widget's surface and picks light or dark, so by default
// the page is transparent and lets it show through. Prepended so a stylesheet
// rule of the same specificity overrides it, e.g. in the artifact's stylesheet:
//
//   html[data-hatch-view="widget"] { --bg: var(--surface); }
if (spaceView === "widget") {
  const style = document.createElement("style");
  style.id = "hatch-widget-background";
  style.textContent =
    'html[data-hatch-view="widget"] { --bg: transparent; background: transparent; }\n' +
    'html[data-hatch-view="widget"] body { background: transparent; }';
  document.head.prepend(style);
}
```

## `client/src/globals.d.ts`

<!-- FILE: client/src/globals.d.ts -->

```ts
declare module "*.css";
```

## `client/src/theme.css`

<!-- FILE: client/src/theme.css -->

```css
/* Web-font slot: uncomment the line below and put your font there. A web-font
   @import must come before the Tailwind import — an @import placed after any
   other rule is a build error, and it is reported against a line number in the
   expanded Tailwind output, far past the end of this file, so the message
   cannot point you at the mistake. */
/* @import url('https://fonts.googleapis.com/css2?family=Your+Font:wght@400..700&display=swap'); */
@import "tailwindcss";
@import "tailwindcss-safe-area";

@theme {
  --text-xs: 12px;
  --text-xs--line-height: 16px;
  --text-sm: 14px;
  --text-sm--line-height: 20px;
  --text-base: 16px;
  --text-base--line-height: 24px;
  --text-lg: 18px;
  --text-lg--line-height: 28px;
  --text-xl: 20px;
  --text-xl--line-height: 28px;
  --text-2xl: 24px;
  --text-2xl--line-height: 32px;
  --text-3xl: 30px;
  --text-3xl--line-height: 36px;
  --text-4xl: 36px;
  --text-4xl--line-height: 40px;
  --text-5xl: 48px;
  --text-5xl--line-height: 52px;
}

:root {
  color-scheme: light dark;
  --bg: #c3d4e8;
  --surface: rgba(255,255,255,0.55);
  --text: #1e3a5f;
  --dim: #5a7290;
  --border: rgba(30,58,95,0.15);
  --accent: #1e3a5f;
  --on-accent: #ffffff;
  --radius: 16px;
  --space-surface: var(--surface);
  --space-surface-alt: var(--surface);
  --space-muted: var(--dim);
  --space-border: var(--border);
  --space-accent: var(--accent);
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #16283f;
    --surface: rgba(255,255,255,0.08);
    --text: #e8eef6;
    --dim: #9db4cc;
    --border: rgba(255,255,255,0.14);
    --accent: #a8c8e0;
    --on-accent: #16283f;
  }
}

/* Phone tap targets: at least 32px tall. */
@layer base {
  button, [role="button"], select, summary, input:not([type="checkbox"], [type="radio"]) {
    min-height: 2rem;
  }
}
```

## `client/src/widget-kit/index.ts`

<!-- FILE: client/src/widget-kit/index.ts -->

```ts
// Widget kit: the default way to build this artifact's widget.
//
// A widget sits on a home screen or a watch beside other widgets, often as a
// picture the host took of this page. The kit gives it a shared shape (32px
// corners, a 12px margin with 16px at the top, clear of the iOS widget's menu
// button, and 40px fully rounded buttons), type roles and colors,
// so it only has to supply content. Containers (photos, panels, buttons) sit
// at the 12px margin, and what is inside them sits further in: text is always
// 24px from the widget's edge, and 24px inside a photo that runs off the
// edges. Keep that when you compose your own:
//
//   <WidgetFrame>            the root: fills the box, keeps the margin, never scrolls
//     <Glance … />           one value with its supporting lines and its level
//     <Progress … />         a number toward a goal
//     <List … />             a few rows in order
//     <Status … />           a state and since when
//     <Prompt … />           a question or offer
//     <Gallery … />          a title and a few pictures
//   </WidgetFrame>
//
// and PhotoWithDetail, which puts a photo of what the widget is about beside or
// above any of them, or any other detail:
//
//   <WidgetFrame>
//     <PhotoWithDetail photo={{ src, alt, title, subtitle }}>
//       <Glance … />         or <List … />, a paragraph, a chart
//     </PhotoWithDetail>
//   </WidgetFrame>
//
// Its `bleed` runs the photo off the widget's edges: "side" off the three on
// its side, "full" off all four, with the title and detail over it in white.
// Use "full" when the photo is the point (a place, a dish, a person). Give
// the layout inside the same title as the photo's `title`: the kit shows the
// name once, on the photo where it shows and in the layout where it drops.
//
// Pick the layout from what the widget says, fill its slots, and stop. The
// layouts already use the sizes and colors below, so don't restate them or
// branch on size. Slots that matter at every size:
//
//   format   how numbers read; money is { style: "currency", currency } with
//            the currency code the Space's data uses
//   rows, bars or trend   the second thing a medium or large widget shows (the
//            next items, this week by day with zeros for empty days, a recent
//            line); without one, the large size has nothing to add
//   tone     a level's color: ok, warn, alert (and neutral for ordinary
//            readings in a chart); only when the data has a level
//
// Colors. The page is transparent and the host paints the widget's standard
// surface, light or dark. The widget draws in its Space's own colors: text,
// secondary text, lines, and the accent for marks and the primary button all
// come from the Space's theme, so a widget looks like its Space without
// naming a color. `<WidgetFrame surface>` paints the Space's own surface
// behind it, for a design that needs one. Buttons take a role, not a color:
// the primary is the action, the secondary the way to pass.
//
// Icons. Every icon slot (a layout's `icon`, Glance's `noteIcon`, an Action's
// `icon`) takes a glyph from `@space/icons` when the Space's template has
// icons, as the Muse template does: import it by name, `import { PlantGlyph }
// from "@space/icons"`, and pass `icon={PlantGlyph}`; the kit paints it at its
// size in the text's color. Without `@space/icons` (the base template), pass
// an element such as an inline <svg>, or leave the slot empty.
//
// Buttons. Tapping the widget opens the Space. Action, Actions and the
// layouts' `action` and `actions` slots are for a widget the builder guidance
// allows controls on; leave them out otherwise. Where they are allowed and a
// familiar icon says an action unmistakably (CheckGlyph for done or OK,
// XGlyph for cancel, PlusGlyph for add), use it alone:
// `<Action icon={…} iconOnly label="…" … />`, a 40px round button named by
// its label, in the words of the Space's own action.
//
// Text on a photo. Media and PhotoWithDetail put a photo's name, and a
// full-bleed photo's content, on a gradient scrim in white. When you set text
// on a photo yourself, do the same: give the photo's box `position:
// relative` and put the text in `<div className="widget-scrim">…</div>`, a
// caption box along the photo's bottom (`data-edge="top"` for its top) with
// the gradient behind it.
//
// Read layouts.tsx for each layout's slots and what it shows at each size, and
// primitives.tsx for the parts (Value, Ring, Bar, Bars, Sparkline, Rows, Media,
// Pill, Tag, Note, RelativeTime, Action, Actions) to compose inside
// <WidgetFrame> when no layout fits. Sizes go by Tailwind's names with
// Hatch's values, the scale the Muse theme and @hatch/muse-ui use: corners
// rounded-3xl (32, the widget), rounded-xl (20, a container at the margin) and
// rounded-md (12, small pictures side by side); spacing on Tailwind's 4px
// step, spacing-3 (12) for the margin and spacing-6 (24) for text from the
// edge; type text-5xl, text-3xl, text-lg, text-base, text-sm, text-xs, with
// Hatch's footnote (13) and caption-2 (11, the smallest). widget.css sets that
// scale for the widget view, so Tailwind classes in a widget match the kit.
// The kit's type roles are classes on it: widget-value-large (text-5xl),
// widget-value (text-3xl), widget-stat (title-2-medium, 22), widget-prompt
// (text-lg), widget-title and widget-lead (text-base), widget-message (15),
// widget-body and widget-subtitle (text-sm), widget-note and widget-name
// (footnote), widget-caption (text-xs) and widget-eyebrow (caption-2), with
// widget-dim and widget-tertiary for secondary text. Text against the
// widget's edge takes `widget-text`, which sets it spacing-3 further in than
// pictures and buttons, to clear the corner.
//
// A widget that needs its own look can leave the layouts, or the whole kit,
// behind; it still fills the box without scrolling and uses real <button>s
// and links for anything tappable.

import "./widget.css";
import "./host";

export { WidgetArea, WidgetFrame, useWidgetBox, useWidgetHeight, useWidgetSize } from "./WidgetFrame";
export type { WidgetBox } from "./WidgetFrame";
export { Gallery, Glance, List, PhotoWithDetail, Progress, Prompt, Status } from "./layouts";
export type { GalleryItem, WidgetPhoto } from "./layouts";
export {
  Action,
  Actions,
  Bar,
  Bars,
  formatNumber,
  Glyph,
  Media,
  Note,
  Pill,
  Placeholder,
  RelativeTime,
  Ring,
  Rows,
  Sparkline,
  Tag,
  Value,
} from "./primitives";
export type { BarPoint, ListItem, Tone, ValueFormat, WidgetIcon } from "./primitives";
export type { WidgetSize } from "./host";
```

## `client/src/widget-kit/host.ts`

<!-- FILE: client/src/widget-kit/host.ts -->

```ts
// What the host's URL fragment tells a widget, read once on load: the size
// class to lay out for, and the light or dark the host picked. Imported by
// ./index.ts, so any widget built from the kit gets it.

export type WidgetSize = "small" | "medium" | "large" | "watch" | "watch_round";

const params = new URLSearchParams(window.location.hash.slice(1));

/** The size class for the box the page actually has, so a layout chosen from
 *  it is right even when the host's `hatch_size` is approximate. Watch sizes
 *  can't be told from the box, so the host's word is taken for those. */
export function measureWidgetSize(): WidgetSize {
  const requested = params.get("hatch_size");
  if (requested === "watch" || requested === "watch_round") return requested;
  const width = window.innerWidth;
  const height = window.innerHeight;
  if (width <= 0 || height <= 0) {
    return requested === "medium" || requested === "large" ? requested : "small";
  }
  if (width < 250) return "small";
  return height / width < 0.7 ? "medium" : "large";
}

// The host's light or dark, which widget.css follows rather than the device
// setting.
if (params.get("hatch_view") === "widget") {
  const scheme = params.get("hatch_theme");
  if (scheme === "light" || scheme === "dark") document.documentElement.dataset.hatchColorScheme = scheme;
}
```

## `client/src/widget-kit/WidgetFrame.tsx`

<!-- FILE: client/src/widget-kit/WidgetFrame.tsx -->

```tsx
// The root of every kit widget. It fills the box the host gave the widget,
// keeps the host's margin, clips, and never scrolls; on a round watch it keeps
// content inside the circle. It stays transparent, so the host's standard
// surface shows, unless `surface` asks for the Space's own. Layouts read the size of the box they are drawn
// in from it: the whole widget here, or the detail beside a photo inside
// PhotoWithDetail, which gives that region its own size.

import { createContext, useContext, useEffect, useState } from "react";
import type { ReactNode } from "react";
import { measureWidgetSize } from "./host";
import type { WidgetSize } from "./host";

export interface WidgetBox {
  width: number;
  height: number;
}

const SizeContext = createContext<WidgetSize>("small");
const BoxContext = createContext<WidgetBox>({ width: 168, height: 168 });

/** The size class of the box a layout is drawn in: `small` (a square about
 *  168 wide), `medium` (wide and short), `large` (wide and tall), `watch`, or
 *  `watch_round`. Lay out for the class and let CSS fill the real box. */
export function useWidgetSize(): WidgetSize {
  return useContext(SizeContext);
}

/** The box a layout is drawn in, in CSS pixels, margins included: the whole
 *  widget, or a region of it such as the detail beside a photo. */
export function useWidgetBox(): WidgetBox {
  return useContext(BoxContext);
}

/** The height of that box, for a layout that fits as many rows as there is
 *  room for. */
export function useWidgetHeight(): number {
  return useContext(BoxContext).height;
}

/** Gives the layouts inside a region of the widget that region's size, so a
 *  layout placed beside a photo lays out for the room it has. */
export function WidgetArea({ size, box, children }: { size: WidgetSize; box: WidgetBox; children: ReactNode }) {
  return (
    <SizeContext.Provider value={size}>
      <BoxContext.Provider value={box}>{children}</BoxContext.Provider>
    </SizeContext.Provider>
  );
}

export function WidgetFrame({
  surface = false,
  children,
}: {
  /** Paint the Space's own surface (--space-surface) behind the widget, for a
   *  design that needs one. Without it the page stays transparent and the
   *  host's standard surface shows. */
  surface?: boolean;
  children: ReactNode;
}) {
  const [size, setSize] = useState<WidgetSize>(measureWidgetSize);
  const [box, setBox] = useState<WidgetBox>(() => ({ width: window.innerWidth, height: window.innerHeight }));
  useEffect(() => {
    const update = (): void => {
      setSize(measureWidgetSize());
      setBox({ width: window.innerWidth, height: window.innerHeight });
    };
    window.addEventListener("resize", update);
    return () => window.removeEventListener("resize", update);
  }, []);
  return (
    <WidgetArea size={size} box={box}>
      <div
        className="widget-frame"
        data-widget-frame=""
        data-widget-size={size}
        data-widget-surface={surface || undefined}
      >
        {children}
      </div>
    </WidgetArea>
  );
}
```

## `client/src/widget-kit/layouts.tsx`

<!-- FILE: client/src/widget-kit/layouts.tsx -->

```tsx
// Layouts: one per kind of thing a widget shows. Each takes content in
// named slots and decides, from the size of its box, what to show and how
// large:
//
//   Glance     one value with its supporting lines: a count, an amount, a
//              reading and its level, a gate, a travel time
//   Progress   a number toward a goal: a ring, with a bar beside it when there
//              is room
//   List       a few rows in order: next up, top three, what's due
//   Status     a state and since when: open or closed, on or off, done or not
//   Prompt     a question or an offer with one or two buttons, under or beside
//              a picture
//   Gallery    a title and a few pictures to choose between or look at
//
// and one that holds another:
//
//   PhotoWithDetail  a photo of what the widget is about, beside (medium, wide
//                    extra-large) or above (large) a detail, which is any of
//                    the layouts above, a paragraph, or anything else
//
// Render one inside <WidgetFrame>. They never scroll. One size down keeps what
// the widget is for and drops the rest; one size up adds a second thing, never
// the first one drawn bigger. Nothing is cut mid-line: what does not fit is
// left out, so say the most important thing first.
//
// Glance, Progress and Status take that second thing in one of these slots,
// the first one given winning:
//
//   children  anything, drawn in the space
//   rows      ListItem[]: the next few items, as many as fit
//   bars      BarPoint[]: labeled bars, such as each day of this week, or a
//             dense run of readings with a tone each and a `threshold` line
//   trend     number[]: recent values as a line
//
// Fill one whenever the data has it, or the large size has nothing to add.

import { createContext, useContext, useLayoutEffect, useRef, useState } from "react";
import type { ReactNode } from "react";
import { Bar, Bars, formatNumber, Glyph, Media, Note, Pill, Ring, Rows, Sparkline, Tag, Value } from "./primitives";
import type { BarPoint, ListItem, Tone, ValueFormat, WidgetIcon } from "./primitives";
import { useWidgetBox, useWidgetHeight, useWidgetSize, WidgetArea } from "./WidgetFrame";
import type { WidgetBox } from "./WidgetFrame";
import type { WidgetSize } from "./host";

function isCompact(size: WidgetSize): boolean {
  return size === "small" || size === "watch" || size === "watch_round";
}

/** A title row: an optional glyph, the title, and an optional tag at the end. */
/** The title a PhotoWithDetail shows on its photo, for the detail under it:
 *  a layout's title that says the same leaves it to the photo. */
const PhotoTitleContext = createContext<string | null>(null);

function sameName(a: string, b: string): boolean {
  return a.trim().toLowerCase() === b.trim().toLowerCase();
}

/** A layout's title as it shows: none when the photo around it already shows
 *  the same name. Every layout resolves its title through this before
 *  laying out, so the title it lays out around is the one that shows. */
function useShownTitle(title: string | undefined): string | undefined {
  const photoTitle = useContext(PhotoTitleContext);
  return title && photoTitle && sameName(title, photoTitle) ? undefined : title;
}

function Heading({ icon, label, tag }: { icon?: WidgetIcon; label?: string; tag?: ReactNode }) {
  if (!label && !tag) return null;
  return (
    <div className="widget-row" style={{ justifyContent: "space-between", gap: "var(--widget-gap)" }}>
      <div className="widget-row" style={{ minWidth: 0 }}>
        {icon ? <Glyph icon={icon} /> : null}
        {label ? <span className="widget-title widget-truncate">{label}</span> : null}
      </div>
      {tag ? (typeof tag === "string" ? <Tag>{tag}</Tag> : tag) : null}
    </div>
  );
}

/** The slots that give a medium or large widget its second thing. */
interface SecondThing {
  /** The next few items, most important first; as many as fit are shown. */
  rows?: readonly ListItem[];
  /** Labeled bars for recent periods, oldest first: a week of daily totals. */
  bars?: readonly BarPoint[];
  /** A line across the bars at this value, such as a target or a limit. */
  threshold?: number;
  /** Recent values, oldest first, drawn as a line. */
  trend?: readonly number[];
  /** Anything else, drawn in the same space; wins over the others. */
  children?: ReactNode;
}

function secondThing({ rows, bars, threshold, trend, children }: SecondThing, compact: boolean): ReactNode | null {
  if (children !== undefined && children !== null && children !== false) return children;
  if (rows && rows.length > 0) return <Rows items={rows} compact={compact} />;
  if (bars && bars.length > 0) return <Bars points={bars} threshold={threshold} />;
  if (trend && trend.length > 1) return <Sparkline points={trend} />;
  return null;
}

/** A summary fills its cell, except at large with a second thing, where it
 *  sits on top at its own height and leaves the rest to that thing. */
function summaryClass(size: WidgetSize, detail: ReactNode | null): string {
  return size === "large" && detail !== null ? "widget-column widget-text" : "widget-column widget-fill widget-text";
}

/** One value with its supporting lines, and its level when it has one.
 *
 *  small   title, value, level, caption
 *  medium  the same on the left; the second thing on the right
 *  large   the same on top, the level beside the value; the second thing fills
 *          the rest; the note under it */
export function Glance({
  label: given,
  value,
  unit,
  format,
  tone,
  level,
  tag,
  caption,
  note,
  noteLead,
  noteIcon,
  icon,
  action,
  ...second
}: SecondThing & {
  /** What the value is: "Steps today", "UA 123 · United". Inside a
   *  PhotoWithDetail, the same text as the photo's title shows only where
   *  the photo doesn't. */
  label?: string;
  /** A number is formatted with `format`; a string shows as given. */
  value: string | number;
  unit?: string;
  /** How the number reads, such as `{ style: "currency", currency }` with the Space's currency code. */
  format?: ValueFormat;
  /** Colors the value, and the level's pill, by its level. */
  tone?: Tone;
  /** The level in a word or two, as a pill: "High spike", "On track". */
  level?: string;
  /** A short tag beside the title: "boarding in 40 m", "FINAL". */
  tag?: ReactNode;
  /** One short line under the value: a change, a comparison, a place. */
  caption?: ReactNode;
  /** One line of why, shown at large under the second thing. */
  note?: ReactNode;
  /** The bold start of the note: "The sushi rice". */
  noteLead?: ReactNode;
  noteIcon?: WidgetIcon;
  icon?: WidgetIcon;
  /** One <Action>, or an <Actions> of two, under the value. */
  action?: ReactNode;
}) {
  const label = useShownTitle(given);
  const size = useWidgetSize();
  const box = useWidgetBox();
  const compact = isCompact(size);
  const detail = compact ? null : secondThing(second, size === "medium");
  const large = size === "large";
  const pill = level ? <Pill tone={tone}>{level}</Pill> : null;
  const number = (
    <Value unit={unit} format={format} tone={tone} large={large && box.height >= 300} compact={compact}>
      {value}
    </Value>
  );
  // Beside a second thing, a title sits at the top and the value at the
  // bottom, level with the chart's base. With nothing more to show, the title
  // and value stay together, centered (at the top in a large widget), so no
  // empty band opens between them. A small one with both a title and a tag
  // keeps the tag.
  const alone = detail === null;
  const justify = alone ? (large ? "flex-start" : "center") : label || tag || large ? "space-between" : "center";
  const summary = (
    <div
      className={summaryClass(size, detail)}
      style={{ justifyContent: justify, gap: large || alone ? "var(--widget-gap)" : undefined }}
    >
      <Heading icon={icon} label={compact && tag ? undefined : label} tag={size === "watch_round" ? undefined : tag} />
      <div className="widget-column" style={{ gap: 2 }}>
        {large && pill ? (
          <div className="widget-row" style={{ justifyContent: "space-between", alignItems: "flex-start", gap: 8 }}>
            <div style={{ minWidth: 0 }}>{number}</div>
            {pill}
          </div>
        ) : (
          number
        )}
        {!large && pill ? <div style={{ marginTop: 2 }}>{pill}</div> : null}
        {caption ? <div className="widget-subtitle widget-truncate">{caption}</div> : null}
      </div>
    </div>
  );
  const why =
    large && (note || noteLead) ? (
      <Note icon={noteIcon} lead={noteLead}>
        {note}
      </Note>
    ) : null;
  // A round watch has no room for a button; tapping it opens the Space.
  const buttons = action && size !== "watch_round" ? <div style={{ flex: "none" }}>{action}</div> : null;
  if (detail === null) {
    return (
      <>
        {summary}
        {why}
        {buttons}
      </>
    );
  }
  if (size === "medium") {
    return (
      <>
        <div className="widget-split">
          {summary}
          <div className="widget-column" style={{ justifyContent: "flex-end" }}>
            {detail}
          </div>
        </div>
        {buttons}
      </>
    );
  }
  return (
    <>
      <div className="widget-column" style={{ flex: "none" }}>
        {summary}
      </div>
      <div className="widget-column widget-fill" style={{ justifyContent: "flex-end" }}>
        {detail}
      </div>
      {why}
      {buttons}
    </>
  );
}

/** The type role for a number inside a ring, by how much room the ring has. */
function ringRole(text: string, compact: boolean): string {
  if (compact) return text.length <= 5 ? "widget-stat" : "widget-prompt";
  return text.length <= 5 ? "widget-value" : text.length <= 8 ? "widget-stat" : "widget-prompt";
}

/** A number toward a goal.
 *
 *  small, watch  a ring with the number inside, the title under it
 *  medium        the ring on the left; title, caption, bar and action on the right
 *  large         the medium row on top; the second thing fills the rest */
export function Progress({
  label: title,
  value,
  goal,
  unit,
  format,
  caption,
  icon,
  action,
  ...second
}: SecondThing & {
  label: string;
  value: number;
  goal: number;
  /** A word after the goal: "of 8 glasses". Leave it out for money. */
  unit?: string;
  /** How both numbers read, such as `{ style: "currency", currency }` with the Space's currency code. */
  format?: ValueFormat;
  caption?: ReactNode;
  icon?: WidgetIcon;
  action?: ReactNode;
}) {
  const label = useShownTitle(title);
  const size = useWidgetSize();
  const compact = isCompact(size);
  const fraction = goal > 0 ? value / goal : 0;
  const exact = formatNumber(value, format);
  // A small ring has room for about six characters: drop the cents there.
  const shown =
    compact && exact.length > 6 && !Number.isInteger(value)
      ? formatNumber(Math.round(value), { ...format, minimumFractionDigits: 0, maximumFractionDigits: 0 })
      : exact;
  const ring = (
    <Ring value={fraction} thickness={compact ? 11 : 10}>
      <span className={ringRole(shown, compact)}>{shown}</span>
      <span className="widget-caption">
        / {formatNumber(goal, format)}
        {unit ? ` ${unit}` : ""}
      </span>
    </Ring>
  );
  if (compact) {
    return (
      <div className="widget-column widget-fill" style={{ alignItems: "center", gap: 6 }}>
        <div className="widget-fill" style={{ display: "flex", justifyContent: "center", width: "100%" }}>
          {ring}
        </div>
        {label ? (
          <span className="widget-subtitle widget-truncate widget-text" style={{ maxWidth: "100%" }}>
            {label}
          </span>
        ) : null}
      </div>
    );
  }
  const row = (
    <div
      className="widget-split"
      style={{ alignItems: "center", flex: size === "large" ? "none" : undefined, height: size === "large" ? 144 : undefined }}
    >
      <div style={{ display: "flex", flex: "none", height: "100%", aspectRatio: "1" }}>{ring}</div>
      <div className="widget-column widget-text" style={{ justifyContent: "center", gap: 6 }}>
        <Heading icon={icon} label={label} />
        {caption ? <div className="widget-body widget-clamp-2">{caption}</div> : null}
        <Bar value={fraction} />
        {action ? <div style={{ marginTop: 4 }}>{action}</div> : null}
      </div>
    </div>
  );
  if (size === "medium") return row;
  const detail = secondThing(second, false);
  if (detail === null) {
    return (
      <div className="widget-fill" style={{ display: "flex", alignItems: "center" }}>
        {row}
      </div>
    );
  }
  return (
    <>
      {row}
      <div className="widget-column widget-fill" style={{ justifyContent: "flex-end" }}>
        {detail}
      </div>
    </>
  );
}

/** How many rows fit under the heading: the box, less its margins and the
 *  heading, over one row's height. A round watch has less usable height. */
function listRoom(size: WidgetSize, height: number): number {
  if (size === "watch_round") return 2;
  const row = isCompact(size) ? 29 : 31;
  // The frame's 16px top and 12px bottom margins, then the heading.
  return Math.max(1, Math.floor((height - 28 - 44) / row));
}

/** A few rows in order. It shows as many rows as fit (about 3 at small and
 *  medium, 9 at large) and counts the rest on a last line, so pass them most
 *  important first. */
export function List({
  title: given,
  icon,
  tag,
  items,
  empty,
  action,
}: {
  /** What the list is: "Today", "Up next". */
  title: string;
  icon?: WidgetIcon;
  /** A short tag beside the title: "1 overdue". */
  tag?: ReactNode;
  items: readonly ListItem[];
  /** One short line shown when there are no items. */
  empty: string;
  /** One round icon <Action> beside the title. */
  action?: ReactNode;
}) {
  const title = useShownTitle(given);
  const size = useWidgetSize();
  const room = listRoom(size, useWidgetHeight());
  const shown = items.length > room ? items.slice(0, room - 1) : items;
  const more = items.length - shown.length;
  return (
    <>
      <div
        className={`widget-row ${action ? "widget-text-start" : "widget-text"}`}
        style={{ justifyContent: "space-between", gap: "var(--widget-gap)", minHeight: action ? "calc(var(--widget-space) * 10)" : undefined }}
      >
        <div style={{ minWidth: 0, flex: "1 1 0" }}>
          <Heading icon={icon} label={title} tag={tag} />
        </div>
        {action}
      </div>
      {items.length === 0 ? (
        <div className="widget-note widget-dim widget-fill widget-text" style={{ display: "flex", alignItems: "center" }}>
          {empty}
        </div>
      ) : (
        <ul className="widget-list widget-text">
          {shown.map((item) => (
            <li key={item.id} className="widget-list-row" data-done={item.done === true}>
              <span className="widget-list-mark" aria-hidden="true" />
              <span className={`${isCompact(size) ? "widget-note" : "widget-body"} widget-list-title widget-truncate widget-fill`}>
                {item.title}
              </span>
              {item.detail && !isCompact(size) ? (
                <span className="widget-note widget-dim" style={{ flex: "none" }}>
                  {item.detail}
                </span>
              ) : null}
            </li>
          ))}
          {more > 0 ? <li className="widget-list-row widget-list-more widget-caption">+{more}</li> : null}
        </ul>
      )}
    </>
  );
}

/** A state and since when.
 *
 *  small   the title, the state in large type, since when
 *  medium  the same, with the second thing (or `detail`) on the right
 *  large   the same on top; the second thing (or `detail`) fills the rest */
export function Status({
  label: title,
  state,
  since,
  icon,
  tag,
  tone,
  detail,
  action,
  ...second
}: SecondThing & {
  /** What has the state: "Front door", "Build". */
  label: string;
  /** The state in a word or two: "Locked", "Passing". */
  state: string;
  /** When it last changed; pass <RelativeTime> to keep it current. */
  since?: ReactNode;
  icon?: WidgetIcon;
  /** A short tag beside the title: "LIVE". */
  tag?: ReactNode;
  /** Colors the state by its level. */
  tone?: Tone;
  /** A sentence or two about the state, when there is nothing to list. */
  detail?: ReactNode;
  action?: ReactNode;
}) {
  const label = useShownTitle(title);
  const size = useWidgetSize();
  const more = isCompact(size)
    ? null
    : (secondThing(second, size === "medium") ??
      (detail ? (
        <div className={`widget-body widget-text ${size === "medium" ? "widget-clamp-4" : ""}`}>{detail}</div>
      ) : null));
  const summary = (
    <div className={summaryClass(size, more)} style={{ justifyContent: "space-between", gap: size === "large" ? 8 : undefined }}>
      <Heading icon={icon} label={label} tag={tag} />
      <div className="widget-column" style={{ gap: 2 }}>
        <span
          className={`${state.length > (size === "watch_round" ? 5 : 10) ? "widget-stat" : "widget-value"} widget-truncate widget-toned`}
          data-tone={tone}
        >
          {state}
        </span>
        {since ? <span className="widget-subtitle widget-truncate">{since}</span> : null}
      </div>
    </div>
  );
  const buttons = action ? <div style={{ flex: "none" }}>{action}</div> : null;
  if (more === null) {
    return (
      <>
        {summary}
        {buttons}
      </>
    );
  }
  if (size === "medium") {
    return (
      <>
        <div className="widget-split">
          {summary}
          <div className="widget-column" style={{ justifyContent: "flex-end" }}>
            {more}
          </div>
        </div>
        {buttons}
      </>
    );
  }
  return (
    <>
      <div className="widget-column" style={{ flex: "none" }}>
        {summary}
      </div>
      <div className="widget-column widget-fill">{more}</div>
      {buttons}
    </>
  );
}

/** The photo a layout shows. */
export interface WidgetPhoto {
  src?: string | null;
  /** What the photo shows, for people who cannot see it. */
  alt: string;
  /** The thing's name, on the photo: "Salmon poke bowl". */
  title?: string;
  /** A line under the name: "Lunch · 12:40". */
  subtitle?: ReactNode;
}

/** A question or an offer, with one or two buttons when the widget may have
 *  controls, under or beside a picture.
 *
 *  small   the tag, the message, the buttons; no picture
 *  medium  the picture on the left, as tall as the space above the buttons;
 *          the message beside it; the buttons across the bottom. A wide
 *          extra-large widget gives the picture a full-height half.
 *  large   the picture across the top; the message, the note, the buttons
 *
 *  What gives way, in order: the note, then the tag, then the picture. */
export function Prompt({
  photo,
  tag,
  message,
  note,
  actions,
}: {
  photo?: WidgetPhoto;
  /** A short eyebrow over the message: "HEALTH & FITNESS". */
  tag?: ReactNode;
  /** The question or offer, in a sentence or two: "Did the espresso machine
   *  arrive?". */
  message: ReactNode;
  /** A line under it: "Due Sat, Nov 21 · card ending 4821". */
  note?: ReactNode;
  /** One <Action>, or an <Actions> of two, when the widget may have controls. */
  actions?: ReactNode;
}) {
  const size = useWidgetSize();
  const box = useWidgetBox();
  const compact = isCompact(size);
  const tall = size === "medium" && box.height >= 220;
  const roomy = !photo && (size === "large" || tall);
  const text = (grow: boolean) => (
    <div
      className={`widget-column widget-text ${grow ? "widget-fill" : ""}`}
      style={{ gap: 4, justifyContent: roomy ? "center" : "flex-start", flex: grow ? undefined : "none" }}
    >
      {tag && !(size === "medium" && !tall && photo) ? (
        <div>{typeof tag === "string" ? <Tag>{tag}</Tag> : tag}</div>
      ) : null}
      <span
        className={`${roomy ? "widget-stat" : compact || (size === "medium" && !tall) ? "widget-message" : "widget-prompt"} widget-clamp-3`}
      >
        {message}
      </span>
      {note && !compact && (size === "large" || tall) ? <span className="widget-note widget-dim widget-clamp-2">{note}</span> : null}
    </div>
  );
  const buttons = actions ? <div style={{ flex: "none" }}>{actions}</div> : null;
  if (compact || !photo) {
    return (
      <>
        {text(true)}
        {buttons}
      </>
    );
  }
  if (size === "medium") {
    if (tall) {
      return (
        <div className="widget-split">
          <Media {...photo} style={{ flex: "1 1 0", height: "100%" }} />
          <div className="widget-column" style={{ gap: "var(--widget-margin)" }}>
            {text(true)}
            {buttons}
          </div>
        </div>
      );
    }
    return (
      <>
        <div className="widget-split">
          <Media {...photo} title={undefined} subtitle={undefined} style={{ flex: "none", height: "100%", aspectRatio: "1" }} />
          {text(true)}
        </div>
        {buttons}
      </>
    );
  }
  return (
    <>
      <Media {...photo} large style={{ flex: "1 1 0", minHeight: 72 }} />
      {text(false)}
      {buttons}
    </>
  );
}

export interface GalleryItem {
  src?: string | null;
  alt: string;
  /** A short name under the picture: "Look 1: Tailored suit". */
  caption?: string;
}

/** A title and a few pictures to choose between or look at.
 *
 *  small   the title; the first two pictures under it
 *  medium  the title; up to four pictures in a row
 *  large   the title; up to four pictures in two rows */
export function Gallery({
  title: given,
  tag,
  items,
}: {
  /** What the pictures are: "Which image do you prefer?". */
  title: string;
  /** A short tag beside the title: "68°". */
  tag?: ReactNode;
  items: readonly GalleryItem[];
}) {
  const title = useShownTitle(given);
  const size = useWidgetSize();
  const shown = items.slice(0, isCompact(size) ? 2 : 4);
  const captions = !isCompact(size) && shown.some((item) => item.caption);
  const grid = size === "large" && shown.length > 2;
  return (
    <>
      <div className="widget-text">
        <Heading label={title} tag={isCompact(size) ? undefined : tag} />
      </div>
      <div
        className="widget-fill"
        style={{
          display: "grid",
          gap: 8,
          gridTemplateColumns: `repeat(${grid ? 2 : shown.length}, minmax(0, 1fr))`,
          gridAutoRows: "minmax(0, 1fr)",
        }}
      >
        {shown.map((item, index) => (
          <div key={index} className="widget-column" style={{ gap: 4 }}>
            <Media src={item.src} alt={item.alt} corner="small" style={{ flex: "1 1 0", minHeight: 0 }} />
            {captions ? <span className="widget-caption widget-truncate">{item.caption ?? ""}</span> : null}
          </div>
        ))}
      </div>
    </>
  );
}

/** The size class a detail lays out for, from the room beside or under the
 *  photo: narrow (a standard medium widget) is small; short is medium; room
 *  to stack is large. */
/** How much of a full-bleed photo's height the detail takes, from the bottom:
 *  enough for a value and a line at medium and large, so the photo shows. */
function fullShare(size: WidgetSize): number {
  if (size === "small") return 0.56;
  return size === "large" ? 0.4 : 0.6;
}

function detailSize(box: WidgetBox): WidgetSize {
  if (box.width < 250) return "small";
  return box.height < 160 ? "medium" : "large";
}

/** A photo of what the widget is about, with a detail.
 *
 *  Inset (the default), the photo sits in the widget's margin with rounded
 *  corners:
 *  small, watch          the detail alone; a photo has no room
 *  medium, wide          the photo on the left, cropped tall; the detail
 *                        beside it, 12px from it
 *  large                 the photo across the top; the detail under it
 *
 *  `bleed="side"` runs the photo off the widget's three edges on its side
 *  (left, top and bottom at medium; top, left and right at large), with the
 *  same placements. A photo off the edges is a container at the widget's
 *  edge, so what is on it sits 24px inside it, and the detail's text sits
 *  24px from it. `bleed="full"` fills the whole widget with the photo,
 *  off all four edges, at small, medium and large: the photo's `title` (and
 *  `subtitle`, above small) at the top, and the detail at the bottom, kept
 *  to the room of a small or medium widget so the photo shows between them,
 *  all 24px inside the photo and in white on a scrim. For a place, a dish, a person, where the photo
 *  is the point. Numbers stay white there; a level shows in its pill and bars. Watch
 *  sizes show the detail alone.
 *
 *  The detail is any other layout (a Glance with its chart and note, a List,
 *  a Status), a paragraph, or anything else, and lays out for the room it
 *  gets: beside the photo in a standard medium widget, that is the room of a
 *  small one. The photo comes from the Space's own data, never decoration.
 *
 *  Give a layout in the detail the thing's name as its title (the same text
 *  as the photo's `title`): where the photo shows the title, the layout
 *  leaves it to the photo, and where the photo drops (small), it shows. */
export function PhotoWithDetail({
  photo,
  bleed,
  children,
}: {
  photo: WidgetPhoto;
  bleed?: "side" | "full";
  children: ReactNode;
}) {
  const size = useWidgetSize();
  const outer = useWidgetBox();
  const region = useRef<HTMLDivElement>(null);
  const margin = 12;
  // The frame's top and bottom margins together (16 + 12).
  const marginsY = 28;
  const beside = size === "medium";
  // Without a photo to sit on, white text would have nothing behind it, so a
  // full bleed lays out as the default.
  const full = bleed === "full" && Boolean(photo.src) && !(size === "watch" || size === "watch_round");
  const side = bleed === "side";
  // First render: estimate the detail's room from the widget's box, so the
  // detail does not lay out twice when the measurement matches.
  const [inner, setInner] = useState<WidgetBox>(() => {
    const height = outer.height - marginsY;
    if (full) return { width: outer.width - margin * 2, height: Math.round(height * fullShare(size)) };
    const photoWidth = side ? Math.round(outer.height * 0.8) - margin : Math.round(height * 0.8);
    return beside
      ? { width: outer.width - margin * 2 - photoWidth - 12, height }
      : { width: outer.width - margin * 2, height: Math.round(height * 0.58) - 8 };
  });
  useLayoutEffect(() => {
    const element = region.current;
    if (!element) return;
    const measure = (): void => {
      const next = { width: element.clientWidth, height: element.clientHeight };
      setInner((current) => (current.width === next.width && current.height === next.height ? current : next));
    };
    measure();
    const observer = new ResizeObserver(measure);
    observer.observe(element);
    return () => observer.disconnect();
  }, [size, full]);
  if (isCompact(size) && !full) return <>{children}</>;
  // Layouts read their box with margins included, as for a whole widget.
  const box = { width: inner.width + margin * 2, height: inner.height + marginsY };
  // Where the photo shows its title, a layout in the detail titled the same
  // leaves the name to the photo; where the photo drops, the title shows.
  const shownTitle = photo.title && photo.src ? photo.title : null;
  const detail = (
    <div ref={region} className="widget-column widget-fill" style={{ gap: "var(--widget-gap)" }}>
      <WidgetArea size={detailSize(box)} box={box}>
        <PhotoTitleContext.Provider value={shownTitle}>{children}</PhotoTitleContext.Provider>
      </WidgetArea>
    </div>
  );
  if (full) {
    return (
      <>
        <Media {...photo} title={undefined} subtitle={undefined} bleed="full" />
        <div className="widget-over-photo">
          {photo.title ? (
            <div className="widget-column widget-text" style={{ gap: 1, minWidth: 0 }}>
              <span className="widget-title widget-truncate">{photo.title}</span>
              {photo.subtitle && size !== "small" ? (
                <span className="widget-note widget-dim widget-truncate">{photo.subtitle}</span>
              ) : null}
            </div>
          ) : null}
          <div
            ref={region}
            className="widget-column"
            style={{ gap: "var(--widget-gap)", marginTop: "auto", height: `${fullShare(size) * 100}%`, flex: "none" }}
          >
            <WidgetArea size={detailSize(box)} box={box}>
              <PhotoTitleContext.Provider value={photo.title ?? null}>{children}</PhotoTitleContext.Provider>
            </WidgetArea>
          </div>
        </div>
      </>
    );
  }
  if (beside) {
    return (
      <div className="widget-split" data-bleed={side ? "side" : undefined}>
        <Media
          {...photo}
          bleed={side ? "start" : undefined}
          style={{ flex: "none", height: side ? undefined : "100%", aspectRatio: "4 / 5" }}
        />
        {detail}
      </div>
    );
  }
  return (
    <>
      <Media {...photo} large bleed={side ? "top" : undefined} style={{ height: side ? "calc(42% + 12px)" : "42%" }} />
      {detail}
    </>
  );
}
```

## `client/src/widget-kit/primitives.tsx`

<!-- FILE: client/src/widget-kit/primitives.tsx -->

```tsx
// Small parts the layouts are built from. Use them directly when no layout in
// ./layouts.tsx fits the content. They draw with the kit's tokens (see
// widget.css): the Space's own colors, on the host's light or dark surface.

import { useEffect, useLayoutEffect, useRef, useState } from "react";
import type { CSSProperties, ReactNode } from "react";
import { Icon } from "@hatch/space-sdk/icons";
import type { IconGlyph } from "@hatch/space-sdk/icons";

/** How a number reads: `Intl.NumberFormat` options. Money is
 *  `{ style: "currency", currency }` with the currency code the Space's own
 *  data or formatting uses (EUR, GBP, JPY); a percent of 0 to 1 is
 *  `{ style: "percent" }`. Without one, numbers get digit grouping. */
export type ValueFormat = Intl.NumberFormatOptions;

/** A number as the widget shows it: "3,000", "$1,154.75", "72%". Whole
 *  numbers show no decimals unless `format` asks for them. */
export function formatNumber(value: number, format?: ValueFormat): string {
  const digits =
    format?.minimumFractionDigits !== undefined || format?.maximumFractionDigits !== undefined
      ? {}
      : Number.isInteger(value)
        ? { maximumFractionDigits: 0 }
        : format?.style === "currency"
          ? { minimumFractionDigits: 2, maximumFractionDigits: 2 }
          : { maximumFractionDigits: 1 };
  try {
    return new Intl.NumberFormat(undefined, { ...digits, ...format }).format(value);
  } catch {
    return String(value);
  }
}

/** A level's color: `ok` (in range, done, a win), `warn` (elevated, due
 *  soon), `alert` (high, overdue, a conflict), `neutral` (ordinary readings in
 *  a chart), or `accent` (the Space's accent). Use one only when the data
 *  has a level. */
export type Tone = "accent" | "ok" | "warn" | "alert" | "neutral";

/** The focal number, with its unit. Long values step down a size so they fit. */
export function Value({
  children,
  unit,
  format,
  tone,
  large = false,
  compact = false,
}: {
  /** A number is formatted with `format`; a string shows as given. */
  children: string | number;
  unit?: string;
  format?: ValueFormat;
  /** Colors the number by its level. */
  tone?: Tone;
  /** The largest size, for a large widget's one number. */
  large?: boolean;
  /** A small widget's box: a value longer than five characters steps down. */
  compact?: boolean;
}) {
  const text = typeof children === "number" ? formatNumber(children, format) : children;
  const role =
    text.length > 9 || (compact && text.length > 5)
      ? "widget-stat"
      : large && text.length <= 5
        ? "widget-value-large"
        : "widget-value";
  return (
    <div className="widget-value-line">
      <span className={`${role} widget-truncate widget-toned`} data-tone={tone}>
        {text}
      </span>
      {unit ? <span className="widget-subtitle">{unit}</span> : null}
    </div>
  );
}

/** A circular gauge. `value` runs 0 to 1; children sit in the middle. */
export function Ring({
  value,
  thickness = 10,
  children,
}: {
  value: number;
  thickness?: number;
  children?: ReactNode;
}) {
  const fraction = Math.min(1, Math.max(0, Number.isFinite(value) ? value : 0));
  const radius = 50 - thickness / 2;
  const circumference = 2 * Math.PI * radius;
  // Round ends reach half the thickness past each end of the dash, so the
  // dash is drawn that much shorter and starts that much later: the arc then
  // covers exactly its fraction, and the gap before 100% stays visible.
  const dash = Math.max(0, circumference * fraction - thickness);
  return (
    <div className="widget-ring" role="img" aria-label={`${Math.round(fraction * 100)}%`}>
      <svg viewBox="0 0 100 100" aria-hidden="true">
        <circle className="widget-ring-track" cx="50" cy="50" r={radius} strokeWidth={thickness} />
        {fraction >= 1 ? (
          <circle className="widget-ring-arc" cx="50" cy="50" r={radius} strokeWidth={thickness} />
        ) : fraction > 0 ? (
          <circle
            className="widget-ring-arc"
            cx="50"
            cy="50"
            r={radius}
            strokeWidth={thickness}
            strokeDasharray={`${dash} ${circumference}`}
            strokeDashoffset={-thickness / 2}
          />
        ) : null}
      </svg>
      {children ? <div className="widget-ring-center">{children}</div> : null}
    </div>
  );
}

/** A horizontal gauge. `value` runs 0 to 1. */
export function Bar({ value }: { value: number }) {
  const fraction = Math.min(1, Math.max(0, Number.isFinite(value) ? value : 0));
  return (
    <div className="widget-bar" role="img" aria-label={`${Math.round(fraction * 100)}%`}>
      <span style={{ width: `${fraction * 100}%` }} />
    </div>
  );
}

/** A trend line that fills the space it is given. Needs at least two points. */
export function Sparkline({ points }: { points: readonly number[] }) {
  if (points.length < 2) return null;
  const low = Math.min(...points);
  const span = Math.max(...points) - low || 1;
  const step = 100 / (points.length - 1);
  const path = points
    .map((point, index) => `${index === 0 ? "M" : "L"}${(index * step).toFixed(2)} ${(36 - ((point - low) / span) * 32).toFixed(2)}`)
    .join(" ");
  return (
    <svg className="widget-sparkline" viewBox="0 0 100 40" preserveAspectRatio="none" aria-hidden="true">
      <path className="widget-sparkline-area" d={`${path} L100 40 L0 40 Z`} />
      <path className="widget-sparkline-line" d={path} />
    </svg>
  );
}

export interface BarPoint {
  /** A short name under the bar: "M", "Tue", "Wk 3". Leave every label out
   *  for a dense run of readings. */
  label?: string;
  value: number;
  /** Colors this bar by its level; untoned bars use the accent. */
  tone?: Tone;
}

/** Labeled bars for recent periods, oldest first; the last, usually today, is
 *  drawn strongest. Fills the space it is given. Pass every period, zeros
 *  included: an empty day shows as a stub, which is how a person sees that
 *  nothing happened. Many readings (more than 12) draw as a dense run of thin
 *  bars; give each a `tone` to show levels, and `threshold` to draw the line
 *  they cross, in the same units as the values. */
export function Bars({ points, threshold }: { points: readonly BarPoint[]; threshold?: number }) {
  if (points.length === 0) return null;
  const max = Math.max(0, threshold ?? 0, ...points.map((point) => point.value)) || 1;
  const labeled = points.some((point) => point.label);
  return (
    <div
      className="widget-bars"
      data-dense={points.length > 12}
      role="img"
      aria-label={points.map((point) => `${point.label ?? ""} ${point.value}`.trim()).join(", ")}
    >
      <div className="widget-bars-plot">
        {points.map((point, index) => (
          <div key={index} className="widget-bars-column" data-current={index === points.length - 1}>
            <span
              data-empty={point.value <= 0}
              data-tone={point.value > 0 ? point.tone : undefined}
              style={{ height: `${(Math.max(0, point.value) / max) * 100}%` }}
            />
          </div>
        ))}
        {threshold !== undefined && threshold > 0 ? (
          <div className="widget-bars-threshold" style={{ bottom: `${(threshold / max) * 100}%` }} />
        ) : null}
      </div>
      {labeled ? (
        <div className="widget-bars-labels">
          {points.map((point, index) => (
            <span key={index} className="widget-caption widget-truncate">
              {point.label ?? ""}
            </span>
          ))}
        </div>
      ) : null}
    </div>
  );
}

/** A photo of what the widget is about (the meal, the plant, the place),
 *  cropped to fill its box. With a `title` it carries the thing's name (and a
 *  line under it) on a dark scrim so they read on any photo. The photo comes
 *  from the Space's own data; it is never decoration. Without a photo, or when
 *  it fails to load, the box shows the name on a panel. Size it from the
 *  parent: the layouts place it, or give it a width and height. Its corners
 *  are 20px, concentric with the widget's; `corner="small"` (12px) is for
 *  several pictures side by side. `bleed` runs it off the widget's edges
 *  instead, with no corners of its own: `start` (top, left and bottom),
 *  `top` (top, left and right), or `full` (behind everything); the layouts
 *  set it from PhotoWithDetail's `bleed`. */
export function Media({
  src,
  alt,
  title,
  subtitle,
  large = false,
  corner = "inner",
  bleed,
  style,
}: {
  src?: string | null;
  /** What the photo shows, for people who cannot see it. */
  alt: string;
  title?: string;
  subtitle?: ReactNode;
  /** Larger title type, for a banner across a large widget. */
  large?: boolean;
  corner?: "inner" | "small";
  bleed?: "start" | "top" | "full";
  style?: CSSProperties;
}) {
  const [loaded, setLoaded] = useState(false);
  const [failed, setFailed] = useState(false);
  return (
    <div
      className="widget-media"
      data-loaded={loaded && !failed}
      data-scrim={Boolean(title || subtitle)}
      data-corner={corner === "small" ? "small" : undefined}
      data-bleed={bleed}
      style={style}
    >
      {src && !failed ? (
        <img src={src} alt={alt} onLoad={() => setLoaded(true)} onError={() => setFailed(true)} />
      ) : null}
      {title || subtitle ? (
        <div className="widget-media-text">
          {title ? <span className={`${large ? "widget-prompt" : "widget-media-title"} widget-clamp-2`}>{title}</span> : null}
          {subtitle ? <span className="widget-note widget-truncate">{subtitle}</span> : null}
        </div>
      ) : null}
    </div>
  );
}

/** A level in a word or two ("High spike", "On track"), beside the number it
 *  describes, in the level's color. */
export function Pill({ children, tone }: { children: ReactNode; tone?: Tone }) {
  return (
    <span className="widget-pill" data-tone={tone}>
      {children}
    </span>
  );
}

/** A short label in a chip: an eyebrow over a title ("DAILY ESPRESSO"), or a
 *  tag beside one ("FINAL", "LIVE", "boarding in 40 m"). Uppercase. */
export function Tag({ children, tone }: { children: ReactNode; tone?: Tone }) {
  return (
    <span className="widget-tag widget-eyebrow" data-tone={tone}>
      {children}
    </span>
  );
}

/** What an icon slot takes: a glyph from `@space/icons` in a Space whose
 *  template has icons (the Muse template), such as `CheckGlyph` or
 *  `PlantWght600Glyph`, or any element, such as an inline <svg>. */
export type WidgetIcon = IconGlyph | ReactNode;

function isGlyph(icon: WidgetIcon): icon is IconGlyph {
  return typeof icon === "object" && icon !== null && "paths" in icon && "viewBox" in icon;
}

/** An icon in its box, decorative. A glyph is painted at three quarters of
 *  the box (15px in 20, 18px in 24), as the Muse web app and @hatch/muse-ui
 *  draw them, in the current text color; an element is painted the same
 *  size. The layouts use 20px boxes beside text and 24px in a round button. */
export function Glyph({ icon, box = 20 }: { icon: WidgetIcon; box?: 20 | 24 }) {
  return (
    <span className="widget-glyph" data-box={box} aria-hidden="true">
      {isGlyph(icon) ? <Icon glyph={icon} size={box} decorative /> : icon}
    </span>
  );
}

/** One line of why, under a chart: an optional mark, a bold lead, and the
 *  rest. Clamped to two lines. */
export function Note({ icon, lead, children }: { icon?: WidgetIcon; lead?: ReactNode; children?: ReactNode }) {
  return (
    <div className="widget-why widget-text">
      {icon ? <Glyph icon={icon} /> : null}
      <span className="widget-note widget-clamp-2">
        {lead ? <strong>{lead}</strong> : null}
        {lead && children ? " — " : null}
        {children}
      </span>
    </div>
  );
}

export interface ListItem {
  id: string;
  title: string;
  /** Short text at the end of the row: a time, an amount. */
  detail?: string;
  /** Struck through and dimmed. */
  done?: boolean;
}

/** Rows that fill the space they are given: as many as fit, then a "+N more"
 *  line, so pass them most important first. `compact` uses the smaller type
 *  and drops each row's detail. */
export function Rows({ items, compact = false }: { items: readonly ListItem[]; compact?: boolean }) {
  const list = useRef<HTMLUListElement>(null);
  const [room, setRoom] = useState(items.length);
  useLayoutEffect(() => {
    const element = list.current;
    if (!element) return;
    const row = compact ? 29 : 31;
    const fit = (): void => setRoom(Math.max(1, Math.floor(element.clientHeight / row)));
    fit();
    const observer = new ResizeObserver(fit);
    observer.observe(element);
    return () => observer.disconnect();
  }, [compact]);
  const shown = items.length > room ? items.slice(0, room - 1) : items;
  const more = items.length - shown.length;
  return (
    <ul ref={list} className="widget-list widget-text">
      {shown.map((item) => (
        <li key={item.id} className="widget-list-row" data-done={item.done === true}>
          <span className="widget-list-mark" aria-hidden="true" />
          <span className={`${compact ? "widget-note" : "widget-body"} widget-list-title widget-truncate widget-fill`}>
            {item.title}
          </span>
          {item.detail && !compact ? (
            <span className="widget-note widget-dim" style={{ flex: "none" }}>
              {item.detail}
            </span>
          ) : null}
        </li>
      ))}
      {more > 0 ? <li className="widget-list-row widget-list-more widget-caption">+{more}</li> : null}
    </ul>
  );
}

const RELATIVE_STEPS: readonly [limit: number, divisor: number, unit: Intl.RelativeTimeFormatUnit][] = [
  [60, 1, "second"],
  [3600, 60, "minute"],
  [86_400, 3600, "hour"],
  [604_800, 86_400, "day"],
  [Number.POSITIVE_INFINITY, 604_800, "week"],
];

function relative(date: Date, now: number): string {
  const seconds = Math.round((date.getTime() - now) / 1000);
  const magnitude = Math.abs(seconds);
  const formatter = new Intl.RelativeTimeFormat(undefined, { numeric: "auto", style: "short" });
  if (magnitude < 45) return formatter.format(0, "second");
  for (const [limit, divisor, unit] of RELATIVE_STEPS) {
    if (magnitude < limit) return formatter.format(Math.round(seconds / divisor), unit);
  }
  return formatter.format(0, "second");
}

/** "5 min. ago", kept current in the page, so a picture taken later is still right. */
export function RelativeTime({ date }: { date: Date | number | string }) {
  const [now, setNow] = useState(() => Date.now());
  useEffect(() => {
    const timer = window.setInterval(() => setNow(Date.now()), 30_000);
    return () => window.clearInterval(timer);
  }, []);
  const parsed = date instanceof Date ? date : new Date(date);
  if (Number.isNaN(parsed.getTime())) return null;
  return <time dateTime={parsed.toISOString()}>{relative(parsed, now)}</time>;
}

/** A widget's control: a real button, 40px tall and fully rounded. Tapping
 *  the widget already opens the Space, so most widgets need none. It takes a
 *  role, not a color: `primary` is the action (the default), in the Space's
 *  accent; `secondary` the way to pass. Give `label` the words a person would
 *  use for it. `onPress` may return a promise; the button shows as busy until
 *  it settles. Put two in an <Actions>. An `icon` goes before the label; with
 *  `iconOnly` the button is round and shows the icon alone, `label` naming
 *  it. */
export function Action({
  label,
  onPress,
  kind = "primary",
  icon,
  iconOnly = false,
  children,
}: {
  label: string;
  onPress: () => void | Promise<unknown>;
  kind?: "primary" | "secondary";
  icon?: WidgetIcon;
  iconOnly?: boolean;
  /** What the button shows instead of `label`. A single element makes it round. */
  children?: ReactNode;
}) {
  const [busy, setBusy] = useState(false);
  const press = (): void => {
    if (busy) return;
    const result = onPress();
    if (result instanceof Promise) {
      setBusy(true);
      void result.catch(() => undefined).finally(() => setBusy(false));
    }
  };
  return (
    <button
      type="button"
      className="widget-action"
      data-kind={kind}
      data-shape={(icon && iconOnly) || (children !== undefined && typeof children !== "string") ? "circle" : undefined}
      aria-label={label}
      aria-busy={busy}
      onClick={press}
    >
      {icon ? <Glyph icon={icon} box={iconOnly ? 24 : 20} /> : null}
      {icon && iconOnly ? null : (children ?? label)}
    </button>
  );
}

/** One or two Actions in a row, 8px apart, each as wide as its label needs,
 *  sharing the rest. */
export function Actions({ children }: { children: ReactNode }) {
  return <div className="widget-actions">{children}</div>;
}

/** A stand-in the same shape as text that hasn't loaded, so nothing jumps. */
export function Placeholder({ width = "60%", role = "widget-body" }: { width?: string; role?: string }) {
  return (
    <span className={`${role} widget-placeholder`} style={{ display: "block", width }} aria-hidden="true">
      &nbsp;
    </span>
  );
}
```

## `client/src/widget-kit/widget.css`

<!-- FILE: client/src/widget-kit/widget.css -->

```css
/* Widget kit styles: the shape, type and colors every kit widget shares.
   Imported by ./index.ts, so it loads with the kit and needs no line in
   theme.css. Everything is scoped to the widget view; the app is untouched.

   The page is transparent and the host paints the widget's standard surface,
   light or dark. The widget draws in its Space's own colors: text, secondary
   text, lines and accent come from the Space's theme (--text, --space-muted,
   --space-border, --space-accent), which every template defines for light
   and dark, with a neutral dark or light text as the fallback. A widget whose
   design needs its own surface sets WidgetFrame's `surface`, which paints the
   Space's surface (--space-surface) behind it.

   Level colors (ok, warn, alert) use the palette the templates share (UM in
   Muse Spaces, Tailwind otherwise) through the same --color-* names, with
   Tailwind's values as the fallback. Recolor a widget by overriding these
   variables in your own stylesheet under the same selector, never by editing
   this file. */

html[data-hatch-view="widget"] {
  /* Tailwind's names with Hatch's values: the corner and type scales the
     Muse theme and @hatch/muse-ui use, set here for the widget view so the
     kit and any Tailwind class in a widget (rounded-xl, text-sm) agree in
     every template. Spacing is Tailwind's 4px step (--spacing). */
  --radius-xs: 4px;
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 20px;
  --radius-2xl: 24px;
  --radius-3xl: 32px;
  --text-caption-2: 11px;
  --text-caption-2--line-height: 13px;
  --text-xs: 12px;
  --text-xs--line-height: 16px;
  --text-footnote: 13px;
  --text-footnote--line-height: 18px;
  --text-sm: 14px;
  --text-sm--line-height: 20px;
  --text-subheadline-large: 15px;
  --text-subheadline-large--line-height: 20px;
  --text-base: 16px;
  --text-base--line-height: 22px;
  --text-lg: 18px;
  --text-lg--line-height: 26px;
  --text-title-2-medium: 22px;
  --text-title-2-medium--line-height: 28px;
  --text-2xl: 24px;
  --text-2xl--line-height: 29px;
  --text-3xl: 30px;
  --text-3xl--line-height: 34px;
  --text-4xl: 34px;
  --text-4xl--line-height: 40px;
  --text-5xl: 48px;
  --text-5xl--line-height: 52px;

  /* Hosts round the widget's corners at rounded-3xl (32px) and keep a
     spacing-3 (12px) margin; the top margin is spacing-4 (16px), because the
     iOS widget draws its menu button across the top 16pt. Containers (a photo, a panel, a button) and
     charts sit at the margin, rounded at rounded-xl (20px) so their corners
     stay concentric. Content always sits further in than its container:
     text sits spacing-6 (24px) from the widget's edge, spacing-3 inside a
     container at the margin, and spacing-6 inside a photo that runs off the
     edges, whose edges are the widget's. */
  --widget-space: var(--spacing, 4px);
  --widget-radius: var(--radius-3xl);
  --widget-margin: calc(var(--widget-space) * 3);
  --widget-margin-top: calc(var(--widget-space) * 4);
  --widget-inner-radius: var(--radius-xl);
  --widget-text-inset: calc(var(--widget-space) * 3);
  --widget-gap: calc(var(--widget-space) * 2);

  /* The Space's colors, falling back to a neutral dark or light text.
     Panels, chips and the secondary button are the text color at low
     opacity, so they follow whatever the text is. */
  --widget-fg: var(--text, light-dark(#1d1b20, #ffffff));
  --widget-dim: var(--space-muted, var(--dim, light-dark(#5a5660, rgb(255 255 255 / 0.78))));
  --widget-tertiary: color-mix(in srgb, var(--widget-fg) 50%, transparent);
  --widget-line: var(--space-border, color-mix(in srgb, var(--widget-fg) 12%, transparent));
  --widget-panel: color-mix(in srgb, var(--widget-fg) 6%, transparent);
  --widget-chip: color-mix(in srgb, var(--widget-fg) 10%, transparent);
  /* Marks, rings, bars and the primary button. */
  --widget-accent: var(--space-accent, var(--accent, var(--widget-fg)));
  --widget-primary: var(--widget-accent);
  --widget-on-primary: var(--primary-foreground, light-dark(#ffffff, #1d1b20));
  --widget-secondary: var(--widget-chip);
  --widget-on-secondary: var(--widget-fg);
  --widget-faint: var(--widget-chip);

  /* Levels. */
  --widget-ok: light-dark(
    var(--color-emerald-600, oklch(59.6% 0.145 163.225)),
    var(--color-emerald-400, oklch(76.5% 0.177 163.223))
  );
  --widget-warn: light-dark(
    var(--color-amber-600, oklch(66.6% 0.179 58.318)),
    var(--color-amber-400, oklch(82.8% 0.189 84.429))
  );
  --widget-alert: light-dark(
    var(--color-red-600, oklch(57.7% 0.245 27.325)),
    var(--color-red-400, oklch(70.4% 0.191 22.216))
  );
  --widget-neutral: light-dark(
    var(--color-slate-400, oklch(70.4% 0.04 256.788)),
    var(--color-slate-500, oklch(55.4% 0.046 257.417))
  );
}

/* The host's light or dark, not the device setting. */
html[data-hatch-view="widget"][data-hatch-color-scheme="light"] {
  color-scheme: light;
}
html[data-hatch-view="widget"][data-hatch-color-scheme="dark"] {
  color-scheme: dark;
}

html[data-hatch-view="widget"][data-hatch-size="watch"],
html[data-hatch-view="widget"][data-hatch-size="watch_round"] {
  --widget-gap: var(--widget-space);
  --widget-margin-top: var(--widget-margin);
}

/* The Space's own surface behind the widget, for a design that needs one. */
.widget-frame[data-widget-surface="true"] {
  background: var(--space-surface, var(--surface, light-dark(#ffffff, #1c1c1e)));
}

/* Type roles on the scale above, by Tailwind's name where it has one:
   value-large text-5xl, value text-3xl, stat title-2-medium, prompt text-lg,
   title and lead text-base, message subheadline-large, body and subtitle
   text-sm, note, name and tag footnote, caption text-xs, eyebrow caption-2;
   nothing is under 11px. Values use weight 500 and tabular figures so a
   changing number does not shift. */
.widget-value-large {
  font-size: var(--text-5xl);
  line-height: var(--text-5xl--line-height);
  font-weight: 500;
  letter-spacing: -0.02em;
  font-variant-numeric: tabular-nums;
}
.widget-value {
  font-size: var(--text-3xl);
  line-height: var(--text-3xl--line-height);
  font-weight: 500;
  letter-spacing: -0.015em;
  font-variant-numeric: tabular-nums;
}
.widget-stat {
  font-size: var(--text-title-2-medium);
  line-height: var(--text-title-2-medium--line-height);
  font-weight: 500;
  letter-spacing: -0.01em;
  font-variant-numeric: tabular-nums;
}
.widget-prompt {
  font-size: var(--text-lg);
  line-height: var(--text-lg--line-height);
  font-weight: 500;
}
.widget-title {
  font-size: var(--text-base);
  line-height: var(--text-base--line-height);
  font-weight: 400;
}
.widget-lead {
  font-size: var(--text-base);
  line-height: var(--text-base--line-height);
  font-weight: 400;
}
.widget-lead strong,
.widget-message strong {
  font-weight: 500;
}
.widget-message {
  font-size: var(--text-subheadline-large);
  line-height: var(--text-subheadline-large--line-height);
  font-weight: 500;
}
.widget-name {
  font-size: var(--text-footnote);
  line-height: var(--text-footnote--line-height);
  font-weight: 600;
}
.widget-subtitle {
  font-size: var(--text-sm);
  line-height: var(--text-sm--line-height);
  font-weight: 400;
  color: var(--widget-dim);
}
.widget-body {
  font-size: var(--text-sm);
  line-height: var(--text-sm--line-height);
  font-weight: 400;
}
.widget-note {
  font-size: var(--text-footnote);
  line-height: var(--text-footnote--line-height);
  font-weight: 400;
}
.widget-caption {
  font-size: var(--text-xs);
  line-height: var(--text-xs--line-height);
  font-weight: 400;
  color: var(--widget-dim);
}
.widget-eyebrow {
  font-size: var(--text-caption-2);
  line-height: var(--text-caption-2--line-height);
  font-weight: 500;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.widget-dim {
  color: var(--widget-dim);
}
.widget-tertiary {
  color: var(--widget-tertiary);
}
/* A level's color, on text (a value, a pill) or a bar. */
[data-tone="accent"] {
  --widget-tone: var(--widget-accent);
}
[data-tone="ok"] {
  --widget-tone: var(--widget-ok);
}
[data-tone="warn"] {
  --widget-tone: var(--widget-warn);
}
[data-tone="alert"] {
  --widget-tone: var(--widget-alert);
}
[data-tone="neutral"] {
  --widget-tone: var(--widget-neutral);
}
.widget-toned[data-tone] {
  color: var(--widget-tone);
}
.widget-truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  min-width: 0;
}
.widget-clamp-2,
.widget-clamp-3,
.widget-clamp-4 {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  overflow: hidden;
  min-width: 0;
}
.widget-clamp-2 {
  -webkit-line-clamp: 2;
}
.widget-clamp-3 {
  -webkit-line-clamp: 3;
}
.widget-clamp-4 {
  -webkit-line-clamp: 4;
}

/* Frame: fills the box the host gave it, keeps the margin, never scrolls. */
.widget-frame {
  position: fixed;
  inset: 0;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: var(--widget-gap);
  padding: var(--widget-margin-top) var(--widget-margin) var(--widget-margin);
  overflow: hidden;
  color: var(--widget-fg);
  text-align: start;
  -webkit-user-select: none;
  user-select: none;
  -webkit-font-smoothing: antialiased;
  /* Which sides of the content touch the widget's rounded edge; a region
     beside a picture clears the side that faces it. */
  --widget-inset-start: var(--widget-text-inset);
  --widget-inset-end: var(--widget-text-inset);
}
/* A round watch clips the corners: keep content inside the inscribed square. */
.widget-frame[data-widget-size="watch_round"] {
  padding: 14.6%;
  text-align: center;
  --widget-inset-start: 0px;
  --widget-inset-end: 0px;
}
.widget-frame[data-widget-size="watch_round"] .widget-row,
.widget-frame[data-widget-size="watch_round"] .widget-value-line {
  justify-content: center;
}

/* Text against the widget's edge sits further in than pictures and buttons. */
.widget-text {
  padding-inline: var(--widget-inset-start) var(--widget-inset-end);
}
.widget-text-start {
  padding-inline-start: var(--widget-inset-start);
}
.widget-text-end {
  padding-inline-end: var(--widget-inset-end);
}

.widget-row {
  display: flex;
  align-items: center;
  gap: calc(var(--widget-space) * 1.5);
  min-width: 0;
}
.widget-column {
  display: flex;
  flex-direction: column;
  min-width: 0;
  min-height: 0;
}
.widget-fill {
  flex: 1 1 0;
  min-width: 0;
  min-height: 0;
}
.widget-split {
  display: flex;
  flex: 1 1 0;
  gap: var(--widget-margin);
  min-width: 0;
  min-height: 0;
}
.widget-split > * {
  flex: 1 1 0;
  min-width: 0;
  min-height: 0;
}
/* Side by side, only the outer sides touch the widget's edge. */
.widget-split > :first-child {
  --widget-inset-end: 0px;
}
.widget-split > :last-child {
  --widget-inset-start: 0px;
}
.widget-divider {
  flex: none;
  height: 1px;
  background: var(--widget-line);
}

/* An icon's box (20px, or 24px in a round button), with the glyph painted at
   three quarters of it, as the Muse web app and @hatch/muse-ui draw icons:
   XMDS glyphs fill their viewBox edge to edge. */
.widget-glyph {
  display: inline-flex;
  flex: none;
  align-items: center;
  justify-content: center;
  width: calc(var(--widget-space) * 5);
  height: calc(var(--widget-space) * 5);
}
.widget-glyph[data-box="24"] {
  width: calc(var(--widget-space) * 6);
  height: calc(var(--widget-space) * 6);
}
.widget-glyph > svg {
  flex: none;
  width: 75%;
  height: 75%;
}

/* The unit drops under the number when the two don't fit on one line. */
.widget-value-line {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  column-gap: calc(var(--widget-space) * 1);
  min-width: 0;
}
.widget-value-line > :first-child {
  max-width: 100%;
}

/* List rows. */
.widget-list {
  display: flex;
  flex-direction: column;
  flex: 1 1 0;
  min-height: 0;
  margin: 0;
  padding: 0;
  list-style: none;
}
.widget-list-row {
  display: flex;
  align-items: center;
  gap: calc(var(--widget-space) * 2);
  min-width: 0;
  padding: calc(var(--widget-space) * 1.25) 0;
  border-top: 1px solid var(--widget-line);
}
.widget-list-row:first-child {
  border-top: 0;
}
.widget-list-row[data-done="true"] .widget-list-title {
  color: var(--widget-dim);
  text-decoration: line-through;
}
.widget-list-mark {
  flex: none;
  width: calc(var(--widget-space) * 2);
  height: calc(var(--widget-space) * 2);
  border-radius: calc(infinity * 1px);
  background: var(--widget-accent);
}
.widget-list-row[data-done="true"] .widget-list-mark {
  background: var(--widget-chip);
}
.widget-list-more {
  padding-inline-start: calc(var(--widget-space) * 4);
}

/* Progress bar. */
.widget-bar {
  position: relative;
  height: calc(var(--widget-space) * 2);
  border-radius: calc(infinity * 1px);
  background: var(--widget-chip);
  overflow: hidden;
}
.widget-bar > span {
  position: absolute;
  inset-block: 0;
  inset-inline-start: 0;
  border-radius: inherit;
  background: var(--widget-accent);
}

/* Ring: the number sits in the middle of the arc. */
.widget-ring {
  position: relative;
  flex: none;
  aspect-ratio: 1;
  max-height: 100%;
  max-width: 100%;
}
.widget-ring > svg {
  display: block;
  width: 100%;
  height: 100%;
  transform: rotate(-90deg);
}
.widget-ring-track {
  fill: none;
  stroke: var(--widget-chip);
}
.widget-ring-arc {
  fill: none;
  stroke: var(--widget-accent);
  stroke-linecap: round;
}
.widget-ring-center {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}

/* Bars: one column per period, the current one strongest. There is no track
   behind a bar, so an empty period reads as empty, not as a full grey bar; a
   zero shows as a short stub on the baseline. Columns keep a bar's width, so a
   few periods sit at the start instead of spreading across the widget; many
   (dense) narrow to fit. */
.widget-bars {
  display: flex;
  flex: 1 1 0;
  flex-direction: column;
  gap: calc(var(--widget-space) * 1);
  min-height: 0;
}
.widget-bars-plot,
.widget-bars-labels {
  display: flex;
  gap: calc(var(--widget-space) * 1.5);
  min-width: 0;
}
.widget-bars-plot {
  position: relative;
  flex: 1 1 0;
  min-height: 0;
}
.widget-bars[data-dense="true"] .widget-bars-plot,
.widget-bars[data-dense="true"] .widget-bars-labels {
  gap: calc(var(--widget-space) * 0.75);
}
.widget-bars-column,
.widget-bars-labels > span {
  flex: 1 1 0;
  min-width: 0;
  max-width: calc(var(--widget-space) * 10);
}
.widget-bars[data-dense="true"] .widget-bars-column,
.widget-bars[data-dense="true"] .widget-bars-labels > span {
  max-width: none;
}
.widget-bars-column {
  display: flex;
  align-items: flex-end;
  justify-content: center;
  min-height: 0;
}
.widget-bars-labels > span {
  text-align: center;
}
.widget-bars-column > span {
  width: 100%;
  max-width: calc(var(--widget-space) * 6);
  min-height: 3px;
  border-radius: 5px;
  background: var(--widget-accent);
  opacity: 0.45;
}
.widget-bars[data-dense="true"] .widget-bars-column > span {
  border-radius: 3px;
}
.widget-bars-column[data-current="true"] > span {
  opacity: 1;
}
.widget-bars-column > span[data-tone] {
  background: var(--widget-tone);
  opacity: 1;
}
.widget-bars-column > span[data-empty="true"] {
  background: var(--widget-chip);
  opacity: 1;
}
.widget-bars-threshold {
  position: absolute;
  inset-inline: 0;
  border-top: 1.5px dashed var(--widget-dim);
  opacity: 0.7;
  pointer-events: none;
}

.widget-sparkline {
  display: block;
  width: 100%;
  height: 100%;
  min-height: 0;
  overflow: visible;
}
.widget-sparkline-line {
  fill: none;
  stroke: var(--widget-accent);
  stroke-width: 2;
  stroke-linecap: round;
  stroke-linejoin: round;
  vector-effect: non-scaling-stroke;
}
.widget-sparkline-area {
  fill: var(--widget-accent);
  opacity: 0.12;
  stroke: none;
}

/* Action: a widget's control, a real button 40px tall and fully rounded. It
   takes a role, not a color: the primary is the action, in the Space's
   accent; the secondary is the way to pass. */
.widget-actions {
  display: flex;
  flex: none;
  gap: calc(var(--widget-space) * 2);
  min-width: 0;
}
.widget-actions > .widget-action {
  flex: 1 1 auto;
  min-width: 0;
}
/* A round icon button keeps its 40px circle; a row of only those sits at
   the end, where a thumb finds it. */
.widget-actions > .widget-action[data-shape="circle"] {
  flex: none;
}
.widget-actions:not(:has(> .widget-action:not([data-shape="circle"]))) {
  justify-content: flex-end;
}
.widget-action {
  all: unset;
  box-sizing: border-box;
  display: inline-flex;
  flex: none;
  align-items: center;
  justify-content: center;
  gap: calc(var(--widget-space) * 1.5);
  height: calc(var(--widget-space) * 10);
  padding: 0 calc(var(--widget-space) * 4);
  border-radius: calc(infinity * 1px);
  background: var(--widget-primary);
  color: var(--widget-on-primary);
  font-size: var(--text-subheadline-large);
  line-height: var(--text-subheadline-large--line-height);
  font-weight: 600;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}
.widget-action[data-kind="secondary"] {
  background: var(--widget-secondary);
  color: var(--widget-on-secondary);
  font-weight: 500;
}
.widget-action[data-shape="circle"] {
  width: calc(var(--widget-space) * 10);
  padding: 0;
}
.widget-action[aria-busy="true"],
.widget-action:disabled {
  opacity: 0.5;
}
.widget-action > svg {
  width: calc(var(--widget-space) * 4.5);
  height: calc(var(--widget-space) * 4.5);
}

/* Media: a photo of what the widget is about, with its name on a scrim. */
.widget-media {
  position: relative;
  flex: none;
  overflow: hidden;
  border-radius: var(--widget-inner-radius);
  background: var(--widget-panel);
  color: var(--widget-fg);
}
.widget-media[data-corner="small"] {
  border-radius: var(--radius-md);
}
.widget-media > img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.widget-media[data-loaded="true"] {
  color: #ffffff;
}
.widget-media[data-loaded="true"][data-scrim="true"]::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgb(0 0 0 / 0.62), rgb(0 0 0 / 0.18) 55%, rgb(0 0 0 / 0) 75%);
}
.widget-media-title {
  font-size: var(--text-subheadline-large);
  line-height: var(--text-subheadline-large--line-height);
  font-weight: 600;
}
.widget-media-text {
  position: absolute;
  inset-inline: var(--widget-margin);
  bottom: calc(var(--widget-space) * 2.5);
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 1px;
  min-width: 0;
}

/* A gradient scrim for text a widget sets on a photo itself: a caption box
   at the photo's bottom (or top), dark at the edge and fading to clear above
   the text, with the text in white at the container inset. The photo's box
   needs position: relative. */
.widget-scrim {
  position: absolute;
  inset-inline: 0;
  bottom: 0;
  display: flex;
  flex-direction: column;
  gap: 1px;
  padding: calc(var(--widget-space) * 10) var(--widget-margin) var(--widget-margin);
  background: linear-gradient(to top, rgb(0 0 0 / 0.65), rgb(0 0 0 / 0.3) 55%, rgb(0 0 0 / 0));
  color: #ffffff;
  --widget-fg: #ffffff;
  --widget-dim: rgb(255 255 255 / 0.84);
  --widget-tertiary: rgb(255 255 255 / 0.64);
}
.widget-scrim[data-edge="top"] {
  top: 0;
  bottom: auto;
  padding: var(--widget-margin) var(--widget-margin) calc(var(--widget-space) * 10);
  background: linear-gradient(to bottom, rgb(0 0 0 / 0.55), rgb(0 0 0 / 0.2) 55%, rgb(0 0 0 / 0));
}

/* A photo off the widget's edges: the host's rounded corners clip it, so it
   has none of its own. */
.widget-media[data-bleed] {
  border-radius: 0;
}
.widget-media[data-bleed="start"] {
  margin-top: calc(-1 * var(--widget-margin-top));
  margin-bottom: calc(-1 * var(--widget-margin));
  margin-inline-start: calc(-1 * var(--widget-margin));
  align-self: stretch;
}
.widget-media[data-bleed="top"] {
  margin-top: calc(-1 * var(--widget-margin-top));
  margin-inline: calc(-1 * var(--widget-margin));
  /* The detail under it starts a full margin below, as at a widget's edge. */
  margin-bottom: calc(var(--widget-margin) - var(--widget-gap));
}
/* A photo off the edges is a container at the widget's edge, so what is on it
   sits 24px inside it on every side, as text sits 24px from the edge of a
   widget. */
.widget-media[data-bleed] > .widget-media-text {
  inset-inline: calc(var(--widget-margin) + var(--widget-text-inset));
  bottom: calc(var(--widget-margin) + var(--widget-text-inset));
}
/* Beside a photo off the edges, the detail is the rest of the widget and
   keeps the standard text inset on the side that faces the photo too. */
.widget-split[data-bleed] > :last-child {
  --widget-inset-start: var(--widget-text-inset);
}
.widget-media[data-bleed="full"] {
  position: absolute;
  inset: 0;
}
.widget-media[data-bleed="full"][data-loaded="true"]::after {
  content: "";
  position: absolute;
  inset: 0;
  background:
    linear-gradient(to bottom, rgb(0 0 0 / 0.4), rgb(0 0 0 / 0) 34%),
    linear-gradient(to top, rgb(0 0 0 / 0.72), rgb(0 0 0 / 0.35) 50%, rgb(0 0 0 / 0) 72%);
}
/* Content over a full-bleed photo: 24px inside it on every side (charts too,
   since the photo is their container), white on the scrim whatever the
   Space's colors, with level colors in their dark shades. Levels are defined
   again here so they resolve for this color-scheme, not the host's. */
.widget-over-photo {
  position: relative;
  z-index: 1;
  display: flex;
  flex: 1 1 0;
  flex-direction: column;
  min-height: 0;
  padding: var(--widget-text-inset);
  /* 24px from the photo's top edge too, under the frame's taller top margin. */
  padding-top: calc(var(--widget-margin) + var(--widget-text-inset) - var(--widget-margin-top));
  --widget-inset-start: 0px;
  --widget-inset-end: 0px;
  color-scheme: dark;
  color: #ffffff;
  --widget-fg: #ffffff;
  --widget-dim: rgb(255 255 255 / 0.84);
  --widget-tertiary: rgb(255 255 255 / 0.64);
  --widget-line: rgb(255 255 255 / 0.28);
  --widget-panel: rgb(255 255 255 / 0.14);
  --widget-chip: rgb(255 255 255 / 0.2);
  --widget-faint: rgb(255 255 255 / 0.2);
  --widget-accent: #ffffff;
  --widget-primary: #ffffff;
  --widget-on-primary: #1d1b20;
  --widget-secondary: rgb(255 255 255 / 0.22);
  --widget-on-secondary: #ffffff;
  --widget-ok: var(--color-emerald-400, oklch(76.5% 0.177 163.223));
  --widget-warn: var(--color-amber-400, oklch(82.8% 0.189 84.429));
  --widget-alert: var(--color-red-400, oklch(70.4% 0.191 22.216));
  --widget-neutral: var(--color-slate-400, oklch(70.4% 0.04 256.788));
}
/* Until the photo loads (or when it fails), the content keeps the widget's own
   colors over the panel the photo leaves. */
.widget-media[data-bleed="full"]:not([data-loaded="true"]) + .widget-over-photo {
  color-scheme: inherit;
  color: var(--widget-fg);
  --widget-fg: inherit;
  --widget-dim: inherit;
  --widget-tertiary: inherit;
  --widget-line: inherit;
  --widget-panel: inherit;
  --widget-chip: inherit;
  --widget-faint: inherit;
  --widget-accent: inherit;
  --widget-primary: inherit;
  --widget-on-primary: inherit;
  --widget-secondary: inherit;
  --widget-on-secondary: inherit;
  --widget-ok: inherit;
  --widget-warn: inherit;
  --widget-alert: inherit;
  --widget-neutral: inherit;
}
.widget-media[data-loaded="true"] + .widget-over-photo .widget-toned[data-tone] {
  color: #ffffff;
}
.widget-media[data-loaded="true"] + .widget-over-photo .widget-pill {
  background: rgb(0 0 0 / 0.45);
}
/* Pill: a level in a word or two beside the number it describes. */
.widget-pill {
  display: inline-flex;
  flex: none;
  align-items: center;
  max-width: 100%;
  padding: calc(var(--widget-space) * 0.75) calc(var(--widget-space) * 2.5);
  border-radius: calc(infinity * 1px);
  background: color-mix(in srgb, var(--widget-tone, var(--widget-fg)) 14%, transparent);
  color: var(--widget-tone, var(--widget-fg));
  font-size: var(--text-footnote);
  line-height: var(--text-footnote--line-height);
  font-weight: 600;
  white-space: nowrap;
}
/* Tag: an eyebrow in a chip ("FINAL", "LIVE", "boarding in 40 m"). */
.widget-tag {
  display: inline-flex;
  flex: none;
  align-items: center;
  max-width: 100%;
  padding: calc(var(--widget-space) * 0.75) calc(var(--widget-space) * 2);
  border-radius: calc(infinity * 1px);
  background: var(--widget-chip);
  white-space: nowrap;
}
.widget-tag[data-tone] {
  background: color-mix(in srgb, var(--widget-tone) 16%, transparent);
  color: var(--widget-tone);
}

/* Note: one line of why, with a mark and a bold lead. */
.widget-why {
  display: flex;
  align-items: flex-start;
  gap: calc(var(--widget-space) * 1.5);
  min-width: 0;
}

.widget-why strong {
  font-weight: 600;
}

.widget-placeholder {
  border-radius: var(--radius-xs);
  background: var(--widget-chip);
  color: transparent;
}
```

## `server/tsconfig.json`

<!-- FILE: server/tsconfig.json -->

```json
{
  "extends": "../tsconfig.base.json",
  "compilerOptions": {
    "lib": ["ES2022"],
    "types": ["bun-types"],
    "outDir": "./dist",
    "rootDir": ".",
    "tsBuildInfoFile": "./.tsbuildinfo.server",
    "paths": {
      "@space/privileged": ["./.generated/privileged.contract"]
    }
  },
  "include": ["src/**/*", ".generated/**/*"]
}
```

## `server/src/schema.ts`

<!-- FILE: server/src/schema.ts -->

```ts
import { integer, sqliteTable, text } from "drizzle-orm/sqlite-core";

// Single-row snapshot (id = 1): the latest successfully fetched health and
// weather payloads as JSON, each with its own as-of instant. A failed refresh
// leaves the previous payload in place.
export const snapshot = sqliteTable("snapshot", {
  id: integer("id").primaryKey(),
  healthJson: text("health_json"),
  weatherJson: text("weather_json"),
  healthAsOf: integer("health_as_of", { mode: "timestamp_ms" }),
  weatherAsOf: integer("weather_as_of", { mode: "timestamp_ms" }),
});

// Latest daily health briefing (id = 1), written by the nightly task via
// saveBriefing and shown in the 健康简报 section. One row, overwritten daily.
export const briefing = sqliteTable("briefing", {
  id: integer("id").primaryKey(),
  date: text("date").notNull(),
  summary: text("summary").notNull(),
  activityNote: text("activity_note").notNull(),
  sleepNote: text("sleep_note").notNull(),
  suggestionsJson: text("suggestions_json").notNull(),
  // Structured display payload {metrics, activityPoints, sleepPoints,
  // suggestionItems} for the icon/card briefing layout; null for briefings
  // written before it existed (client falls back to splitting the notes).
  structuredJson: text("structured_json"),
  alert: text("alert"),
  updatedAt: integer("updated_at", { mode: "timestamp_ms" }),
});
```

## `server/src/actions.ts`

<!-- FILE: server/src/actions.ts -->

```ts
// 每日看板 actions.
//
// Weather is fetched directly from Open-Meteo for the configured city
// (CITY_NAME / LAT / LON below; the template ships an example city).
// Health data comes from the user's own wearable synced into their phone
// health platform (Apple Health or Health Connect) and lives behind the
// agent-side health-cli,
// so a refresh spawns a background agent task that queries it and saves the
// result through saveHealthData. Both paths save only through the SDK refresh
// helpers, so a failed fetch never replaces stored data. Partial syncs are
// labeled, never presented as full-day numbers; missing values stay null and
// render as 暂无数据.

import {
defineAction,
finishBackgroundRefresh,
refreshData,
refreshStatus,
refreshStatusSchema,
startBackgroundRefresh,
z,
type ActionsModule,
type Ctx,
} from "@hatch/space-sdk";
import { eq } from "drizzle-orm";
import * as schema from "./schema";

const HEALTH_KEY = "health";
const WEATHER_KEY = "weather";
const TZ = "Asia/Shanghai";
// 天气城市配置：模板为示例城市，使用前换成自己的城市名与坐标
const CITY_NAME = "示例城市";
const LAT = 30.0;
const LON = 120.0;

// ---------- stored payload shapes ----------

const dayMetricsSchema = z.object({
  date: z.string(),
  stepCount: z.number().nullable(),
  distanceMeters: z.number().nullable(),
  activeKcal: z.number().nullable(),
  restingHr: z.number().nullable(),
  hrAvg: z.number().nullable(),
  hrMax: z.number().nullable(),
  hrMin: z.number().nullable(),
  // Fraction 0..1 as Apple Health reports it.
  oxygen: z.number().nullable(),
  oxygenMin: z.number().nullable(),
  oxygenMax: z.number().nullable(),
  basalKcal: z.number().nullable(),
  flights: z.number().nullable(),
  headphoneDb: z.number().nullable(),
  walkingSpeedMps: z.number().nullable(),
  stepLengthM: z.number().nullable(),
  cyclingMeters: z.number().nullable(),
  recordCount: z.number().nullable(),
});

const sleepSessionSchema = z.object({
  // Local wall-clock "YYYY-MM-DD HH:MM:SS" in Asia/Shanghai, as health-cli emits.
  start: z.string(),
  end: z.string(),
  qualityScore: z.number().nullable(),
  deepSec: z.number().nullable(),
  coreSec: z.number().nullable(),
  remSec: z.number().nullable(),
  awakeSec: z.number().nullable(),
  unspecifiedSec: z.number().nullable(),
  efficiency: z.number().nullable(),
  awakenings: z.number().nullable(),
});

const workoutSchema = z.object({
  type: z.string(),
  start: z.string(),
  end: z.string(),
  distanceMeters: z.number().nullable(),
  durationSec: z.number().nullable(),
  hrAvg: z.number().nullable(),
  hrMax: z.number().nullable(),
  energyKcal: z.number().nullable(),
});

const healthPayloadSchema = z.object({
  coverageComplete: z.boolean(),
  metrics: z.array(dayMetricsSchema),
  sleep: z.array(sleepSessionSchema),
  workouts: z.array(workoutSchema),
  vo2Latest: z
    .object({ date: z.string(), value: z.number() })
    .nullable(),
});
type HealthPayload = z.infer<typeof healthPayloadSchema>;

const weatherDaySchema = z.object({
  date: z.string(),
  code: z.number().nullable(),
  high: z.number().nullable(),
  low: z.number().nullable(),
  feelsHigh: z.number().nullable(),
  feelsLow: z.number().nullable(),
  precipChance: z.number().nullable(),
  windKmh: z.number().nullable(),
  windDirDeg: z.number().nullable(),
});

const weatherPayloadSchema = z.object({
  currentTemp: z.number().nullable(),
  currentFeels: z.number().nullable(),
  currentCode: z.number().nullable(),
  currentWindKmh: z.number().nullable(),
  currentWindDirDeg: z.number().nullable(),
  humidity: z.number().nullable(),
  days: z.array(weatherDaySchema),
});
type WeatherPayload = z.infer<typeof weatherPayloadSchema>;

// ---------- date helpers (Asia/Shanghai) ----------

function shanghaiToday(now = new Date()): string {
  return new Intl.DateTimeFormat("en-CA", {
    timeZone: TZ,
    year: "numeric",
    month: "2-digit",
    day: "2-digit",
  }).format(now);
}

function shiftDate(date: string, days: number): string {
  const d = new Date(`${date}T12:00:00Z`);
  d.setUTCDate(d.getUTCDate() + days);
  return d.toISOString().slice(0, 10);
}

function weekdayLabel(date: string): string {
  const names = ["周日", "周一", "周二", "周三", "周四", "周五", "周六"];
  return names[new Date(`${date}T12:00:00Z`).getUTCDay()] ?? "";
}

function monthDayLabel(date: string): string {
  const [, m = "", d = ""] = date.split("-");
  return `${Number(m)}月${Number(d)}日`;
}

// ---------- 农历（天文历法计算） ----------
// Intl 中国历在个别年份与官方历书差一天（如 2027 年春节），故按
// GB/T 33661 口径自己算：朔日（北京时间）为初一，含冬至的月为
// 十一月，两十一月之间有 13 个月时第一个无中气的月为闰月。

// 太阳视黄经（度），NOAA 近似算法，精度足够判定节气/中气落在哪一天。
function solarLongitude(ms: number): number {
  const jd = ms / 86400000 + 2440587.5;
  const t = (jd - 2451545.0) / 36525;
  const l0 = 280.46646 + t * (36000.76983 + 0.0003032 * t);
  const m = 357.52911 + t * (35999.05029 - 0.0001537 * t);
  const mr = (m * Math.PI) / 180;
  const c =
    (1.914602 - t * (0.004817 + 0.000014 * t)) * Math.sin(mr) +
    (0.019993 - 0.000101 * t) * Math.sin(2 * mr) +
    0.000289 * Math.sin(3 * mr);
  const omega = 125.04 - 1934.136 * t;
  const apparent = l0 + c - 0.00569 - 0.00478 * Math.sin((omega * Math.PI) / 180);
  return ((apparent % 360) + 360) % 360;
}

// 第 k 个朔的时刻（Meeus 算法，k 自 2000-01-06 朔起算），返回 unix ms。
function newMoonMs(k: number): number {
  const t = k / 1236.85;
  const jde =
    2451550.09766 + 29.530588861 * k + 0.00015437 * t * t -
    0.00000015 * t ** 3 + 0.00000000073 * t ** 4;
  const e = 1 - 0.002516 * t - 0.0000074 * t * t;
  const rad = Math.PI / 180;
  const m = (2.5534 + 29.1053567 * k - 0.0000014 * t * t - 0.00000011 * t ** 3) * rad;
  const mp =
    (201.5643 + 385.81693528 * k + 0.0107582 * t * t + 0.00001238 * t ** 3 -
      0.000000058 * t ** 4) * rad;
  const f =
    (160.7108 + 390.67050284 * k - 0.0016118 * t * t - 0.00000227 * t ** 3 +
      0.000000011 * t ** 4) * rad;
  const om = (124.7746 - 1.56375588 * k + 0.0020672 * t * t + 0.00000215 * t ** 3) * rad;
  const corr =
    -0.4072 * Math.sin(mp) + 0.17241 * e * Math.sin(m) + 0.01608 * Math.sin(2 * mp) +
    0.01039 * Math.sin(2 * f) + 0.00739 * e * Math.sin(mp - m) -
    0.00514 * e * Math.sin(mp + m) + 0.00208 * e * e * Math.sin(2 * m) -
    0.00111 * Math.sin(mp - 2 * f) - 0.00057 * Math.sin(mp + 2 * f) +
    0.00056 * e * Math.sin(2 * mp + m) - 0.00042 * Math.sin(3 * mp) +
    0.00042 * e * Math.sin(m + 2 * f) + 0.00038 * e * Math.sin(m - 2 * f) -
    0.00024 * e * Math.sin(2 * mp - m) - 0.00017 * Math.sin(om);
  return (jde + corr - 2440587.5) * 86400000;
}

function lunarDate(date: string): { month: number; day: number; leap: boolean } | null {
  const DAY = 86400000;
  const beijingDate = (ms: number) => new Date(ms + 8 * 3600000).toISOString().slice(0, 10);
  const dateMs = (d: string) => new Date(`${d}T00:00:00+08:00`).getTime();
  const k0 = Math.round((dateMs(date) - Date.UTC(2000, 0, 6)) / (29.530588861 * DAY));
  const starts: string[] = [];
  for (let k = k0 - 18; k <= k0 + 18; k++) starts.push(beijingDate(newMoonMs(k)));

  // 区间内的中气（黄经为 30° 倍数）交节日期。
  const spanStart = dateMs(starts[0] ?? date);
  const spanEnd = dateMs(starts[starts.length - 1] ?? date);
  const zhongqi: { deg: number; date: string }[] = [];
  let prevMs = spanStart;
  let prevLon = solarLongitude(spanStart);
  for (let ms = spanStart + DAY; ms <= spanEnd; ms += DAY) {
    const lon = solarLongitude(ms);
    for (let deg = 0; deg < 360; deg += 30) {
      const signed = (x: number) => ((x - deg + 540) % 360) - 180;
      if (signed(prevLon) < 0 && signed(lon) >= 0) {
        let lo = prevMs;
        let hi = ms;
        for (let i = 0; i < 40; i++) {
          const mid = (lo + hi) / 2;
          if (signed(solarLongitude(mid)) < 0) lo = mid;
          else hi = mid;
        }
        zhongqi.push({ deg, date: beijingDate(hi) });
      }
    }
    prevMs = ms;
    prevLon = lon;
  }

  const inMonth = (i: number, deg?: number) =>
    zhongqi.some(
      (z) =>
        (deg == null || z.deg === deg) &&
        z.date >= (starts[i] ?? "") &&
        z.date < (starts[i + 1] ?? ""),
    );
  const dongzhiMonths: number[] = [];
  for (let i = 0; i < starts.length - 1; i++) if (inMonth(i, 270)) dongzhiMonths.push(i);

  let ti = -1;
  for (let i = 0; i < starts.length - 1; i++) {
    if (date >= (starts[i] ?? "") && date < (starts[i + 1] ?? "")) ti = i;
  }
  if (ti < 0) return null;

  let s = -1;
  let e = -1;
  for (let j = 0; j < dongzhiMonths.length - 1; j++) {
    const a = dongzhiMonths[j] ?? -1;
    const b = dongzhiMonths[j + 1] ?? -1;
    if (ti >= a && ti < b) {
      s = a;
      e = b;
    }
  }
  if (s < 0) return null;

  let leapIdx = -1;
  if (e - s === 13) {
    for (let i = s + 1; i < e; i++) {
      if (!inMonth(i)) {
        leapIdx = i;
        break;
      }
    }
  }
  const seq = [11, 12, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
  let month = 0;
  let leap = false;
  let pos = 0;
  for (let i = s; i < e; i++) {
    if (i === leapIdx) {
      if (i === ti) {
        month = seq[pos - 1] ?? 0;
        leap = true;
      }
      continue;
    }
    if (i === ti) month = seq[pos] ?? 0;
    pos++;
  }
  if (!month) return null;
  const day = Math.round((dateMs(date) - dateMs(starts[ti] ?? date)) / DAY) + 1;
  return { month, day, leap };
}

// 农历小字，如「农历十一月初四」。
function lunarLabel(date: string): string | null {
  const lunar = lunarDate(date);
  if (!lunar) return null;
  const monthNames = [
    "正月", "二月", "三月", "四月", "五月", "六月",
    "七月", "八月", "九月", "十月", "十一月", "腊月",
  ];
  const month = monthNames[lunar.month - 1];
  if (!month) return null;
  const ones = ["", "一", "二", "三", "四", "五", "六", "七", "八", "九"];
  const n = lunar.day;
  const day =
    n <= 10
      ? `初${n === 10 ? "十" : ones[n]}`
      : n < 20
        ? `十${ones[n - 10]}`
        : n === 20
          ? "二十"
          : n < 30
            ? `廿${ones[n - 20]}`
            : "三十";
  return `农历${lunar.leap ? "闰" : ""}${month}${day}`;
}

// ---------- 特殊日子：节日 / 节气 / 法定假期 ----------
// 农历节日与二十四节气按历法实时计算，不写死年份；法定放假/补班只标
// 已公布的年份（2026、2027 国务院办公厅通知），未公布年份不猜。

const SOLAR_FESTIVALS: Record<string, string> = {
  "01-01": "元旦",
  "02-14": "情人节",
  "03-08": "妇女节",
  "03-12": "植树节",
  "04-01": "愚人节",
  "05-01": "劳动节",
  "05-04": "青年节",
  "06-01": "儿童节",
  "08-01": "建军节",
  "09-10": "教师节",
  "10-01": "国庆节",
  "12-25": "圣诞节",
};

// 农历月-日 → 节日（闰月不算）。小年按南方习俗腊月廿四（北方多为腊月廿三，可按所在地改）。
const LUNAR_FESTIVALS: Record<string, string> = {
  "1-1": "春节",
  "1-15": "元宵节",
  "2-2": "龙抬头",
  "5-5": "端午节",
  "7-7": "七夕",
  "7-15": "中元节",
  "8-15": "中秋节",
  "9-9": "重阳节",
  "12-8": "腊八节",
  "12-24": "小年",
};

const SOLAR_TERMS: { name: string; deg: number }[] = [
  { name: "春分", deg: 0 }, { name: "清明", deg: 15 }, { name: "谷雨", deg: 30 },
  { name: "立夏", deg: 45 }, { name: "小满", deg: 60 }, { name: "芒种", deg: 75 },
  { name: "夏至", deg: 90 }, { name: "小暑", deg: 105 }, { name: "大暑", deg: 120 },
  { name: "立秋", deg: 135 }, { name: "处暑", deg: 150 }, { name: "白露", deg: 165 },
  { name: "秋分", deg: 180 }, { name: "寒露", deg: 195 }, { name: "霜降", deg: 210 },
  { name: "立冬", deg: 225 }, { name: "小雪", deg: 240 }, { name: "大雪", deg: 255 },
  { name: "冬至", deg: 270 }, { name: "小寒", deg: 285 }, { name: "大寒", deg: 300 },
  { name: "立春", deg: 315 }, { name: "雨水", deg: 330 }, { name: "惊蛰", deg: 345 },
];

// 节气交节时刻落在 Asia/Shanghai 当天 00:00–24:00 内才算当天。
function solarTermOn(date: string): string | null {
  const start = new Date(`${date}T00:00:00+08:00`).getTime();
  const end = start + 86400000;
  const signed = (lon: number, deg: number) => ((lon - deg + 540) % 360) - 180;
  let prevMs = start;
  let prevLon = solarLongitude(start);
  for (let ms = start + 3600000; ms <= end; ms += 3600000) {
    const lon = solarLongitude(ms);
    for (const term of SOLAR_TERMS) {
      if (signed(prevLon, term.deg) < 0 && signed(lon, term.deg) >= 0) {
        // 二分逼近交节时刻，确认落在当天内（防午夜边界误判）。
        let lo = prevMs;
        let hi = ms;
        for (let i = 0; i < 40; i++) {
          const mid = (lo + hi) / 2;
          if (signed(solarLongitude(mid), term.deg) < 0) lo = mid;
          else hi = mid;
        }
        if (hi >= start && hi < end) return term.name;
      }
    }
    prevMs = ms;
    prevLon = lon;
  }
  return null;
}

// 法定放假区间与调休补班日。来源：国务院办公厅 2026 年通知
// （国办发明电〔2025〕7号）、2027 年通知（国办发明电〔2026〕10号）。
const STATUTORY: Record<string, { holidays: [string, string][]; workdays: string[] }> = {
  "2026": {
    holidays: [
      ["2026-01-01", "2026-01-03"],
      ["2026-02-15", "2026-02-23"],
      ["2026-04-04", "2026-04-06"],
      ["2026-05-01", "2026-05-05"],
      ["2026-06-19", "2026-06-21"],
      ["2026-09-25", "2026-09-27"],
      ["2026-10-01", "2026-10-07"],
    ],
    workdays: ["2026-01-04", "2026-02-14", "2026-02-28", "2026-05-09", "2026-09-20", "2026-10-10"],
  },
  "2027": {
    holidays: [
      ["2027-01-01", "2027-01-03"],
      ["2027-02-05", "2027-02-13"],
      ["2027-04-03", "2027-04-05"],
      ["2027-05-01", "2027-05-05"],
      ["2027-06-09", "2027-06-09"],
      ["2027-09-15", "2027-09-15"],
      ["2027-10-01", "2027-10-07"],
    ],
    workdays: ["2027-01-31", "2027-02-14", "2027-05-08", "2027-09-26", "2027-10-09"],
  },
};

function dayKind(date: string): "假期" | "补班" | null {
  const year = STATUTORY[date.slice(0, 4)];
  if (!year) return null;
  if (year.workdays.includes(date)) return "补班";
  if (year.holidays.some(([a, b]) => date >= a && date <= b)) return "假期";
  return null;
}

// 当天的节日/节气标签（不含假期/补班），多个重合并列。
function specialDayLabels(date: string): string[] {
  const labels: string[] = [];
  const lunar = lunarDate(date);
  if (lunar && !lunar.leap) {
    const name = LUNAR_FESTIVALS[`${lunar.month}-${lunar.day}`];
    if (name) labels.push(name);
  }
  // 除夕 = 正月初一前一天（腊月廿九或三十）。
  const tomorrowLunar = lunarDate(shiftDate(date, 1));
  if (tomorrowLunar?.month === 1 && tomorrowLunar.day === 1) labels.push("除夕");

  const solar = SOLAR_FESTIVALS[date.slice(5)];
  if (solar) labels.push(solar);
  const [, m = 0, d = 0] = date.split("-").map(Number);
  const dow = new Date(`${date}T12:00:00Z`).getUTCDay();
  if (m === 5 && dow === 0 && d >= 8 && d <= 14) labels.push("母亲节");
  if (m === 6 && dow === 0 && d >= 15 && d <= 21) labels.push("父亲节");

  const term = solarTermOn(date);
  if (term) labels.push(term === "清明" ? "清明节" : term);

  return [...new Set(labels)];
}

// 明天预告：明天有节日/节气、要补班、或假期从明天开始时才提示。
function tomorrowNote(today: string): string | null {
  const tomorrow = shiftDate(today, 1);
  const labels = specialDayLabels(tomorrow);
  const kind = dayKind(tomorrow);
  const parts = [...labels];
  if (kind === "补班") parts.push("补班");
  else if (kind === "假期" && dayKind(today) !== "假期") parts.push("假期");
  return parts.length ? `明天${parts.join(" · ")}` : null;
}

// ---------- weather fetch ----------

async function fetchWeather(signal: AbortSignal): Promise<WeatherPayload> {
  const url =
    `https://api.open-meteo.com/v1/forecast?latitude=${LAT}&longitude=${LON}` +
    `&current=temperature_2m,apparent_temperature,weather_code,wind_speed_10m,wind_direction_10m,relative_humidity_2m` +
    `&daily=weather_code,temperature_2m_max,temperature_2m_min,apparent_temperature_max,apparent_temperature_min,precipitation_probability_max,wind_speed_10m_max,wind_direction_10m_dominant` +
    `&timezone=Asia%2FShanghai&forecast_days=3`;
  const res = await fetch(url, { signal });
  if (!res.ok) throw new Error(`天气源返回 ${res.status}`);
  const json = (await res.json()) as {
    current?: Record<string, number | string | null>;
    daily?: Record<string, (number | string | null)[]>;
  };
  const cur = json.current ?? {};
  const daily = json.daily ?? {};
  const dates = (daily.time ?? []) as string[];
  const num = (v: unknown): number | null =>
    typeof v === "number" && Number.isFinite(v) ? v : null;
  const at = (key: string, i: number) => num((daily[key] ?? [])[i]);
  return {
    currentTemp: num(cur.temperature_2m),
    currentFeels: num(cur.apparent_temperature),
    currentCode: num(cur.weather_code),
    currentWindKmh: num(cur.wind_speed_10m),
    currentWindDirDeg: num(cur.wind_direction_10m),
    humidity: num(cur.relative_humidity_2m),
    days: dates.map((date, i) => ({
      date,
      code: at("weather_code", i),
      high: at("temperature_2m_max", i),
      low: at("temperature_2m_min", i),
      feelsHigh: at("apparent_temperature_max", i),
      feelsLow: at("apparent_temperature_min", i),
      precipChance: at("precipitation_probability_max", i),
      windKmh: at("wind_speed_10m_max", i),
      windDirDeg: at("wind_direction_10m_dominant", i),
    })),
  };
}

// ---------- snapshot storage ----------

async function saveSnapshotPart(
  ctx: Ctx,
  part: "health" | "weather",
  payload: HealthPayload | WeatherPayload,
) {
  const db = ctx.db<typeof schema>();
  const now = new Date();
  const values =
    part === "health"
      ? { id: 1, healthJson: JSON.stringify(payload), healthAsOf: now }
      : { id: 1, weatherJson: JSON.stringify(payload), weatherAsOf: now };
  await db
    .insert(schema.snapshot)
    .values(values)
    .onConflictDoUpdate({ target: schema.snapshot.id, set: values });
  ctx.invalidateQueries();
}

async function loadSnapshot(ctx: Ctx) {
  const db = ctx.db<typeof schema>();
  const rows = await db
    .select()
    .from(schema.snapshot)
    .where(eq(schema.snapshot.id, 1))
    .limit(1);
  const row = rows[0];
  const parse = <T,>(json: string | null | undefined, s: z.ZodType<T>): T | null => {
    if (!json) return null;
    try {
      const r = s.safeParse(JSON.parse(json));
      return r.success ? r.data : null;
    } catch {
      return null;
    }
  };
  return {
    health: parse(row?.healthJson, healthPayloadSchema),
    weather: parse(row?.weatherJson, weatherPayloadSchema),
    healthAsOf: row?.healthAsOf?.toISOString() ?? null,
    weatherAsOf: row?.weatherAsOf?.toISOString() ?? null,
  };
}

// ---------- daily health briefing ----------

// Structured, glanceable briefing layout: metric chips with a status,
// one-line points for activity/sleep, and titled suggestion cards. All
// optional so briefings written in the old long-text shape still load.
const briefingMetricSchema = z.object({
  label: z.string().trim().min(1).max(12),
  value: z.string().trim().min(1).max(16),
  unit: z.string().trim().max(8).nullable().optional(),
  // good=达标 low=偏低 watch=留意 neutral=仅展示
  status: z.enum(["good", "low", "watch", "neutral"]),
  statusLabel: z.string().trim().max(8).nullable().optional(),
  hint: z.string().trim().max(24).nullable().optional(),
});
const briefingStructuredSchema = z.object({
  metrics: z.array(briefingMetricSchema).max(6).optional(),
  activityPoints: z.array(z.string().trim().min(1).max(60)).max(5).optional(),
  sleepPoints: z.array(z.string().trim().min(1).max(60)).max(5).optional(),
  suggestionItems: z
    .array(
      z.object({
        title: z.string().trim().min(1).max(16),
        detail: z.string().trim().min(1).max(80),
      }),
    )
    .min(1)
    .max(4)
    .optional(),
});
type BriefingStructured = z.infer<typeof briefingStructuredSchema>;

const briefingSchema = z.object({
  date: z.string().regex(/^\d{4}-\d{2}-\d{2}$/, "date 需为 YYYY-MM-DD"),
  summary: z.string().trim().min(1),
  activityNote: z.string().trim().min(1),
  sleepNote: z.string().trim().min(1),
  suggestions: z.array(z.string().trim().min(1)).min(1).max(4),
  alert: z.string().trim().min(1).nullable().optional(),
  metrics: briefingStructuredSchema.shape.metrics,
  activityPoints: briefingStructuredSchema.shape.activityPoints,
  sleepPoints: briefingStructuredSchema.shape.sleepPoints,
  suggestionItems: briefingStructuredSchema.shape.suggestionItems,
});
type Briefing = z.infer<typeof briefingSchema>;

type LoadedBriefing = Omit<
  Briefing,
  "alert" | "metrics" | "activityPoints" | "sleepPoints" | "suggestionItems"
> & {
  alert: string | null;
  metrics: NonNullable<BriefingStructured["metrics"]> | null;
  activityPoints: string[] | null;
  sleepPoints: string[] | null;
  suggestionItems: NonNullable<BriefingStructured["suggestionItems"]> | null;
};

async function loadBriefing(ctx: Ctx): Promise<LoadedBriefing | null> {
  const db = ctx.db<typeof schema>();
  const rows = await db
    .select()
    .from(schema.briefing)
    .where(eq(schema.briefing.id, 1))
    .limit(1);
  const row = rows[0];
  if (!row) return null;
  let suggestions: string[] = [];
  try {
    const parsed = z.array(z.string()).safeParse(JSON.parse(row.suggestionsJson));
    if (parsed.success) suggestions = parsed.data;
  } catch {
    suggestions = [];
  }
  let structured: BriefingStructured = {};
  if (row.structuredJson) {
    try {
      const parsed = briefingStructuredSchema.safeParse(
        JSON.parse(row.structuredJson),
      );
      if (parsed.success) structured = parsed.data;
    } catch {
      structured = {};
    }
  }
  return {
    date: row.date,
    summary: row.summary,
    activityNote: row.activityNote,
    sleepNote: row.sleepNote,
    suggestions,
    alert: row.alert ?? null,
    metrics: structured.metrics ?? null,
    activityPoints: structured.activityPoints ?? null,
    sleepPoints: structured.sleepPoints ?? null,
    suggestionItems: structured.suggestionItems ?? null,
  };
}

// ---------- derived view ----------

const WMO: Record<number, string> = {
  0: "晴", 1: "大部晴朗", 2: "多云", 3: "阴", 45: "雾", 48: "雾凇",
  51: "毛毛雨", 53: "毛毛雨", 55: "毛毛雨", 56: "冻毛毛雨", 57: "冻毛毛雨",
  61: "小雨", 63: "中雨", 65: "大雨", 66: "冻雨", 67: "冻雨",
  71: "小雪", 73: "中雪", 75: "大雪", 77: "雪粒",
  80: "阵雨", 81: "阵雨", 82: "暴雨", 85: "阵雪", 86: "阵雪",
  95: "雷阵雨", 96: "雷阵雨伴冰雹", 99: "雷阵雨伴冰雹",
};
const weatherWord = (code: number | null) =>
  code == null ? null : (WMO[code] ?? "天气多变");

function windWord(deg: number | null, kmh: number | null): string | null {
  if (kmh == null) return null;
  const dirs = ["北风", "东北风", "东风", "东南风", "南风", "西南风", "西风", "西北风"];
  const dir = deg == null ? "" : (dirs[Math.round(deg / 45) % 8] ?? "");
  const strength =
    kmh < 6 ? "微风" : kmh < 12 ? "轻风" : kmh < 20 ? "和风" : kmh < 29 ? "清劲风" : "强风";
  return `${dir}${strength}（约 ${Math.round(kmh)} km/h）`;
}

const round1 = (n: number) => Math.round(n * 10) / 10;
const fmtTemp = (n: number | null) => (n == null ? null : `${Math.round(n)}°C`);

function clothingAdvice(today: z.infer<typeof weatherDaySchema> | undefined): string | null {
  if (!today || today.high == null || today.low == null) return null;
  const { high, low } = today;
  const parts: string[] = [];
  if (high >= 30) parts.push("短袖短裤就行，注意防晒补水");
  else if (high >= 26) parts.push("短袖为主，怕空调冷带件薄外套");
  else if (high >= 22) parts.push("长袖或短袖加薄外套，早晚凉一点");
  else if (high >= 18) parts.push("长袖加一件外套，早晚按最低温穿");
  else if (high >= 14) parts.push("毛衣或卫衣加外套");
  else if (high >= 10) parts.push("厚外套或薄羽绒，内搭毛衣");
  else parts.push("羽绒服安排上，注意保暖");
  if (high - low >= 8) parts.push(`昼夜温差 ${Math.round(high - low)} 度，晚上回来别只按白天穿`);
  if ((today.precipChance ?? 0) >= 50) parts.push("降雨概率不低，出门带伞");
  else if ((today.precipChance ?? 0) >= 30) parts.push("可能有雨，包里塞把伞稳妥些");
  if ((today.windKmh ?? 0) >= 25) parts.push("风偏大，外套选防风的");
  return parts.join("。") + "。";
}

function buildView(
  health: HealthPayload | null,
  weather: WeatherPayload | null,
  today: string,
) {
  const yesterday = shiftDate(today, -1);
  const metrics = [...(health?.metrics ?? [])].sort((a, b) => a.date.localeCompare(b.date));
  const finished = metrics.filter((m) => m.date < today);
  const latestDay = finished[finished.length - 1] ?? null;
  const todayPartial = metrics.find((m) => m.date === today) ?? null;
  const sleepSessions = [...(health?.sleep ?? [])].sort((a, b) => a.end.localeCompare(b.end));
  const lastSleep = sleepSessions[sleepSessions.length - 1] ?? null;

  const sleepTotalSec = (s: z.infer<typeof sleepSessionSchema>) =>
    (s.deepSec ?? 0) + (s.coreSec ?? 0) + (s.remSec ?? 0) + (s.unspecifiedSec ?? 0);

  // Partial-sync labeling: coverage flag, a thin record count on the latest
  // finished day, or data that stops before yesterday.
  const partialNotes: string[] = [];
  if (health && !health.coverageComplete) {
    partialNotes.push("Apple Health 数据只同步了一部分，下面的活动数字是阶段值、不是全天数");
  }
  if (latestDay && (latestDay.recordCount ?? 48) < 40) {
    partialNotes.push(
      `${monthDayLabel(latestDay.date)}的活动数据记录不完整（${latestDay.recordCount ?? 0}/48 个时段），步数等为阶段值`,
    );
  }
  if (health && (!latestDay || latestDay.date < yesterday)) {
    partialNotes.push(
      latestDay
        ? `活动数据只同步到 ${monthDayLabel(latestDay.date)}，之后的数据还没同步过来`
        : "活动数据还没同步过来",
    );
  }
  if (health && lastSleep && lastSleep.end.slice(0, 10) < yesterday) {
    partialNotes.push(`睡眠数据只同步到 ${monthDayLabel(lastSleep.end.slice(0, 10))} 早上那一晚`);
  }

  const trendDates = Array.from({ length: 7 }, (_, i) => shiftDate(yesterday, i - 6));
  const byDate = new Map(metrics.map((m) => [m.date, m]));
  const sleepByEndDate = new Map(sleepSessions.map((s) => [s.end.slice(0, 10), s]));

  const weatherToday = weather?.days.find((d) => d.date === today);
  const weatherTomorrow = weather?.days.find((d) => d.date === shiftDate(today, 1));

  // One-line summary from real values only.
  const summaryParts: string[] = [];
  if (lastSleep) {
    const hrs = round1(sleepTotalSec(lastSleep) / 3600);
    const endDate = lastSleep.end.slice(0, 10);
    const when = endDate === today ? "昨晚" : endDate === yesterday ? "前晚" : `${monthDayLabel(endDate)}那晚`;
    summaryParts.push(
      `${when}睡了 ${hrs} 小时${lastSleep.qualityScore != null ? `，质量分 ${Math.round(lastSleep.qualityScore)}` : ""}`,
    );
  }
  if (weatherToday) {
    const word = weatherWord(weatherToday.code);
    summaryParts.push(
      `今天${CITY_NAME}${word ?? ""}，${fmtTemp(weatherToday.high) ?? ""} / ${fmtTemp(weatherToday.low) ?? ""}` +
        ((weatherToday.precipChance ?? 0) >= 40
          ? `，降雨概率约 ${Math.round(weatherToday.precipChance ?? 0)}%，记得带伞`
          : ""),
    );
  }

  const restingDay = [...finished].reverse().find((m) => m.restingHr != null) ?? null;
  const oxygenDay = [...finished].reverse().find((m) => m.oxygen != null) ?? null;

  // 更多健康数据 tiles: latest finished day first, falling back per-field to
  // the most recent day that has the value (labeled with its date).
  type Day = z.infer<typeof dayMetricsSchema>;
  const pick = <K extends keyof Day>(key: K) => {
    const day = [...finished].reverse().find((m) => m[key] != null) ?? null;
    return day ? { value: day[key] as number, date: day.date } : null;
  };
  const tile = (
    label: string,
    picked: { value: number; date: string } | null,
    format: (v: number) => string,
  ) =>
    picked
      ? {
          label,
          value: format(picked.value),
          dateLabel:
            picked.date === yesterday ? "昨日" : monthDayLabel(picked.date),
        }
      : null;
  const active = pick("activeKcal");
  const basal = pick("basalKcal");
  const totalKcal =
    latestDay?.activeKcal != null && latestDay?.basalKcal != null
      ? {
          label: "总消耗",
          value: `${Math.round(latestDay.activeKcal + latestDay.basalKcal)} 千卡`,
          dateLabel:
            latestDay.date === yesterday ? "昨日" : monthDayLabel(latestDay.date),
        }
      : null;
  const oxygenRange =
    oxygenDay?.oxygenMin != null && oxygenDay?.oxygenMax != null
      ? {
          label: "血氧范围",
          value: `${Math.round(oxygenDay.oxygenMin * 100)}–${Math.round(oxygenDay.oxygenMax * 100)}%`,
          dateLabel:
            oxygenDay.date === yesterday ? "昨日" : monthDayLabel(oxygenDay.date),
        }
      : null;
  const hrRangeDay =
    [...finished].reverse().find((m) => m.hrMin != null && m.hrMax != null) ?? null;
  const hrRange = hrRangeDay
    ? {
        label: "心率范围",
        value: `${Math.round(hrRangeDay.hrMin ?? 0)}–${Math.round(hrRangeDay.hrMax ?? 0)} 次/分`,
        dateLabel:
          hrRangeDay.date === yesterday ? "昨日" : monthDayLabel(hrRangeDay.date),
      }
    : null;
  const moreTiles = [
    totalKcal,
    tile("活动卡路里", active, (v) => `${Math.round(v)} 千卡`),
    tile("基础代谢", basal, (v) => `${Math.round(v)} 千卡`),
    tile("步行距离", pick("distanceMeters"), (v) => `${round1(v / 1000)} 公里`),
    tile("爬楼", pick("flights"), (v) => `${Math.round(v)} 层`),
    hrRange,
    oxygenRange,
    tile("耳机音量", pick("headphoneDb"), (v) => `${Math.round(v)} dB`),
    tile("步行速度", pick("walkingSpeedMps"), (v) => `${round1(v * 3.6)} km/h`),
    tile("步长", pick("stepLengthM"), (v) => `${Math.round(v * 100)} cm`),
    tile("骑行距离", pick("cyclingMeters"), (v) => `${round1(v / 1000)} 公里`),
    health?.vo2Latest
      ? {
          label: "最大摄氧量",
          value: `${round1(health.vo2Latest.value)} mL/kg·min`,
          dateLabel: monthDayLabel(health.vo2Latest.date),
        }
      : null,
  ].filter((t): t is NonNullable<typeof t> => t != null);

  const workouts = [...(health?.workouts ?? [])].sort((a, b) =>
    a.start.localeCompare(b.start),
  );
  const lastWorkout = workouts[workouts.length - 1] ?? null;
  const workoutNames: Record<string, string> = {
    walking: "步行",
    cycling: "骑行",
    running: "跑步",
    swimming: "游泳",
    hiking: "徒步",
  };
  const workoutView = (wk: z.infer<typeof workoutSchema>) => ({
    typeLabel: workoutNames[wk.type] ?? wk.type,
    start: wk.start,
    distanceKm: wk.distanceMeters == null ? null : round1(wk.distanceMeters / 1000),
    durationMin: wk.durationSec == null ? null : Math.round(wk.durationSec / 60),
    hrAvg: wk.hrAvg == null ? null : Math.round(wk.hrAvg),
    hrMax: wk.hrMax == null ? null : Math.round(wk.hrMax),
    energyKcal: wk.energyKcal == null ? null : Math.round(wk.energyKcal),
  });
  // 当天运动上主卡：优先今天，没有则看数据日（最近一个完整日）。
  const todayWorkouts = workouts.filter((wk) => wk.start.slice(0, 10) === today);
  const dataDayWorkouts = latestDay
    ? workouts.filter((wk) => wk.start.slice(0, 10) === latestDay.date)
    : [];
  const mainWorkouts = (todayWorkouts.length ? todayWorkouts : dataDayWorkouts).map(
    workoutView,
  );
  const mainWorkoutsDate = todayWorkouts.length
    ? today
    : dataDayWorkouts.length
      ? (latestDay?.date ?? null)
      : null;

  // 异常波动：最新完整日 vs 此前最多 14 天均值。累计类指标在部分同步时
  // 不判定（偏低是同步问题，不是波动）。
  const anomalies: { label: string; text: string }[] = [];
  const priorDays = latestDay
    ? finished.filter((m) => m.date < latestDay.date).slice(-14)
    : [];
  const mean = (vals: (number | null)[]) => {
    const nums = vals.filter((v): v is number => v != null);
    return nums.length >= 3 ? nums.reduce((s, v) => s + v, 0) / nums.length : null;
  };
  const dayWord = latestDay?.date === yesterday ? "昨日" : "最近一天";
  const latestPartial =
    !latestDay ||
    (latestDay.recordCount ?? 48) < 40 ||
    !(health?.coverageComplete ?? true);
  const pctCheck = (
    label: string,
    current: number | null,
    baseline: number | null,
    format: (v: number) => string,
  ) => {
    if (current == null || baseline == null || baseline <= 0) return;
    const ratio = current / baseline - 1;
    if (Math.abs(ratio) < 0.4) return;
    anomalies.push({
      label,
      text: `${label} ${dayWord} ${format(current)}，平时约 ${format(baseline)}，${ratio > 0 ? "高" : "低"}了 ${Math.round(Math.abs(ratio) * 100)}%`,
    });
  };
  if (latestDay && !latestPartial) {
    pctCheck("步数", latestDay.stepCount, mean(priorDays.map((m) => m.stepCount)), (v) =>
      `${Math.round(v)} 步`,
    );
    pctCheck(
      "活动卡路里",
      latestDay.activeKcal,
      mean(priorDays.map((m) => m.activeKcal)),
      (v) => `${Math.round(v)} 千卡`,
    );
    pctCheck(
      "步行距离",
      latestDay.distanceMeters,
      mean(priorDays.map((m) => m.distanceMeters)),
      (v) => `${round1(v / 1000)} 公里`,
    );
    pctCheck("爬楼", latestDay.flights, mean(priorDays.map((m) => m.flights)), (v) =>
      `${Math.round(v)} 层`,
    );
  }
  if (latestDay?.restingHr != null) {
    const base = mean(priorDays.map((m) => m.restingHr));
    if (base != null && Math.abs(latestDay.restingHr - base) >= 8) {
      anomalies.push({
        label: "静息心率",
        text: `静息心率 ${dayWord} ${Math.round(latestDay.restingHr)} 次/分，平时约 ${Math.round(base)} 次/分，${latestDay.restingHr > base ? "高" : "低"}了 ${Math.round(Math.abs(latestDay.restingHr - base))} 次/分`,
      });
    }
  }
  if (lastSleep) {
    const hrs = sleepTotalSec(lastSleep) / 3600;
    const priorSleep = sleepSessions.slice(0, -1).slice(-14);
    const base =
      priorSleep.length >= 3
        ? priorSleep.reduce((s, x) => s + sleepTotalSec(x) / 3600, 0) / priorSleep.length
        : null;
    if (hrs < 6 || (base != null && Math.abs(hrs - base) >= 1.5)) {
      anomalies.push({
        label: "睡眠时长",
        text: `最近一晚睡了 ${round1(hrs)} 小时${base != null ? `，平时约 ${round1(base)} 小时，${hrs > base ? "多" : "少"}了 ${round1(Math.abs(hrs - base))} 小时` : ""}`,
      });
    }
  }
  if (oxygenDay?.oxygenMin != null && oxygenDay.oxygenMin < 0.94) {
    anomalies.push({
      label: "血氧",
      text: `血氧最低值 ${Math.round(oxygenDay.oxygenMin * 100)}%（${oxygenDay.date === yesterday ? "昨日" : monthDayLabel(oxygenDay.date)}），低于 94%`,
    });
  }
  const headphoneDay =
    [...finished].reverse().find((m) => m.headphoneDb != null) ?? null;
  if (headphoneDay?.headphoneDb != null && headphoneDay.headphoneDb > 85) {
    anomalies.push({
      label: "耳机音量",
      text: `耳机音量暴露平均 ${Math.round(headphoneDay.headphoneDb)} dB（${headphoneDay.date === yesterday ? "昨日" : monthDayLabel(headphoneDay.date)}），超过 85 dB，耳朵吃不消`,
    });
  }

  // 近 7 天睡眠平均：按起床日落在 [今天-6, 今天] 的夜晚算（同一天多条
  // 记录与趋势图一致取最后一条），缺失的夜晚不补数，标注实际晚数与截至日。
  const sleepAvgWindow = Array.from({ length: 7 }, (_, i) => shiftDate(today, i - 6))
    .map((d) => ({ date: d, session: sleepByEndDate.get(d) }))
    .filter(
      (x): x is { date: string; session: z.infer<typeof sleepSessionSchema> } =>
        x.session != null,
    );
  const sleepAvg = sleepAvgWindow.length
    ? {
        hours: round1(
          sleepAvgWindow.reduce((s, x) => s + sleepTotalSec(x.session) / 3600, 0) /
            sleepAvgWindow.length,
        ),
        nights: sleepAvgWindow.length,
        throughDate: sleepAvgWindow[sleepAvgWindow.length - 1]?.date ?? today,
      }
    : null;

  return {
    date: today,
    weekday: weekdayLabel(today),
    lunar: lunarLabel(today),
    specialDays: specialDayLabels(today),
    dayKind: dayKind(today),
    tomorrowNote: tomorrowNote(today),
    sleepAvg,
    summary: summaryParts.length ? summaryParts.join("。") + "。" : null,
    partialNotes,
    sleep: lastSleep
      ? {
          hours: round1(sleepTotalSec(lastSleep) / 3600),
          totalSec: sleepTotalSec(lastSleep),
          qualityScore: lastSleep.qualityScore,
          start: lastSleep.start,
          end: lastSleep.end,
          deepSec: lastSleep.deepSec,
          coreSec: lastSleep.coreSec,
          remSec: lastSleep.remSec,
          awakeSec: lastSleep.awakeSec,
          efficiency: lastSleep.efficiency,
          awakenings: lastSleep.awakenings,
        }
      : null,
    activity: latestDay
      ? {
          date: latestDay.date,
          isYesterday: latestDay.date === yesterday,
          steps: latestDay.stepCount == null ? null : Math.round(latestDay.stepCount),
          distanceKm:
            latestDay.distanceMeters == null ? null : round1(latestDay.distanceMeters / 1000),
          activeKcal: latestDay.activeKcal == null ? null : Math.round(latestDay.activeKcal),
          partial: (latestDay.recordCount ?? 48) < 40 || !(health?.coverageComplete ?? true),
          todaySteps:
            todayPartial?.stepCount == null ? null : Math.round(todayPartial.stepCount),
        }
      : null,
    heart: restingDay
      ? {
          date: restingDay.date,
          isYesterday: restingDay.date === yesterday,
          restingHr: restingDay.restingHr == null ? null : Math.round(restingDay.restingHr),
          hrAvg: restingDay.hrAvg == null ? null : Math.round(restingDay.hrAvg),
          hrMax: restingDay.hrMax == null ? null : Math.round(restingDay.hrMax),
          hrMin: restingDay.hrMin == null ? null : Math.round(restingDay.hrMin),
          oxygenPct:
            oxygenDay?.oxygen == null ? null : round1(oxygenDay.oxygen * 100),
          oxygenDate: oxygenDay?.date ?? null,
        }
      : null,
    trends: {
      sleepHours: trendDates.map((d) => {
        const s = sleepByEndDate.get(d);
        return { date: d, value: s ? round1(sleepTotalSec(s) / 3600) : null };
      }),
      steps: trendDates.map((d) => {
        const m = byDate.get(d);
        return { date: d, value: m?.stepCount == null ? null : Math.round(m.stepCount) };
      }),
      restingHr: trendDates.map((d) => {
        const m = byDate.get(d);
        return { date: d, value: m?.restingHr == null ? null : Math.round(m.restingHr) };
      }),
    },
    moreTiles,
    anomalies,
    mainWorkouts,
    mainWorkoutsDate,
    latestWorkout: lastWorkout ? workoutView(lastWorkout) : null,
    weather:
      weather && weatherToday
        ? {
            currentTemp: weather.currentTemp == null ? null : round1(weather.currentTemp),
            currentFeels: weather.currentFeels == null ? null : round1(weather.currentFeels),
            currentWord: weatherWord(weather.currentCode),
            humidity: weather.humidity == null ? null : Math.round(weather.humidity),
            wind: windWord(weather.currentWindDirDeg, weather.currentWindKmh),
            today: {
              word: weatherWord(weatherToday.code),
              high: weatherToday.high == null ? null : Math.round(weatherToday.high),
              low: weatherToday.low == null ? null : Math.round(weatherToday.low),
              feelsLow:
                weatherToday.feelsLow == null ? null : Math.round(weatherToday.feelsLow),
              precipChance:
                weatherToday.precipChance == null
                  ? null
                  : Math.round(weatherToday.precipChance),
              wind: windWord(weatherToday.windDirDeg, weatherToday.windKmh),
            },
            tomorrow: weatherTomorrow
              ? {
                  word: weatherWord(weatherTomorrow.code),
                  high: weatherTomorrow.high == null ? null : Math.round(weatherTomorrow.high),
                  low: weatherTomorrow.low == null ? null : Math.round(weatherTomorrow.low),
                  precipChance:
                    weatherTomorrow.precipChance == null
                      ? null
                      : Math.round(weatherTomorrow.precipChance),
                }
              : null,
            clothing: clothingAdvice(weatherToday),
          }
        : null,
  };
}

const trendPoint = z.object({ date: z.string(), value: z.number().nullable() });

const dashboardResponse = z.object({
  view: z.object({
    date: z.string(),
    weekday: z.string(),
    lunar: z.string().nullable(),
    specialDays: z.array(z.string()),
    dayKind: z.enum(["假期", "补班"]).nullable(),
    tomorrowNote: z.string().nullable(),
    sleepAvg: z
      .object({ hours: z.number(), nights: z.number(), throughDate: z.string() })
      .nullable(),
    summary: z.string().nullable(),
    partialNotes: z.array(z.string()),
    sleep: z
      .object({
        hours: z.number(),
        totalSec: z.number(),
        qualityScore: z.number().nullable(),
        start: z.string(),
        end: z.string(),
        deepSec: z.number().nullable(),
        coreSec: z.number().nullable(),
        remSec: z.number().nullable(),
        awakeSec: z.number().nullable(),
        efficiency: z.number().nullable(),
        awakenings: z.number().nullable(),
      })
      .nullable(),
    activity: z
      .object({
        date: z.string(),
        isYesterday: z.boolean(),
        steps: z.number().nullable(),
        distanceKm: z.number().nullable(),
        activeKcal: z.number().nullable(),
        partial: z.boolean(),
        todaySteps: z.number().nullable(),
      })
      .nullable(),
    heart: z
      .object({
        date: z.string(),
        isYesterday: z.boolean(),
        restingHr: z.number().nullable(),
        hrAvg: z.number().nullable(),
        hrMax: z.number().nullable(),
        hrMin: z.number().nullable(),
        oxygenPct: z.number().nullable(),
        oxygenDate: z.string().nullable(),
      })
      .nullable(),
    trends: z.object({
      sleepHours: z.array(trendPoint),
      steps: z.array(trendPoint),
      restingHr: z.array(trendPoint),
    }),
    moreTiles: z.array(
      z.object({ label: z.string(), value: z.string(), dateLabel: z.string() }),
    ),
    anomalies: z.array(z.object({ label: z.string(), text: z.string() })),
    mainWorkouts: z.array(
      z.object({
        typeLabel: z.string(),
        start: z.string(),
        distanceKm: z.number().nullable(),
        durationMin: z.number().nullable(),
        hrAvg: z.number().nullable(),
        hrMax: z.number().nullable(),
        energyKcal: z.number().nullable(),
      }),
    ),
    mainWorkoutsDate: z.string().nullable(),
    latestWorkout: z
      .object({
        typeLabel: z.string(),
        start: z.string(),
        distanceKm: z.number().nullable(),
        durationMin: z.number().nullable(),
        hrAvg: z.number().nullable(),
        hrMax: z.number().nullable(),
        energyKcal: z.number().nullable(),
      })
      .nullable(),
    weather: z
      .object({
        currentTemp: z.number().nullable(),
        currentFeels: z.number().nullable(),
        currentWord: z.string().nullable(),
        humidity: z.number().nullable(),
        wind: z.string().nullable(),
        today: z.object({
          word: z.string().nullable(),
          high: z.number().nullable(),
          low: z.number().nullable(),
          feelsLow: z.number().nullable(),
          precipChance: z.number().nullable(),
          wind: z.string().nullable(),
        }),
        tomorrow: z
          .object({
            word: z.string().nullable(),
            high: z.number().nullable(),
            low: z.number().nullable(),
            precipChance: z.number().nullable(),
          })
          .nullable(),
        clothing: z.string().nullable(),
      })
      .nullable(),
  }),
  briefing: z
    .object({
      date: z.string(),
      summary: z.string(),
      activityNote: z.string(),
      sleepNote: z.string(),
      suggestions: z.array(z.string()),
      alert: z.string().nullable(),
      metrics: z.array(briefingMetricSchema).nullable(),
      activityPoints: z.array(z.string()).nullable(),
      sleepPoints: z.array(z.string()).nullable(),
      suggestionItems: z
        .array(z.object({ title: z.string(), detail: z.string() }))
        .nullable(),
    })
    .nullable(),
  healthAsOf: z.string().nullable(),
  weatherAsOf: z.string().nullable(),
  healthStatus: refreshStatusSchema,
  weatherStatus: refreshStatusSchema,
});

const refreshResponse = z.object({
  healthStatus: refreshStatusSchema,
  weatherStatus: refreshStatusSchema,
  weatherError: z.string().nullable(),
});

function healthTaskMessage(today: string): string {
  const start = shiftDate(today, -15);
  const workoutStart = shiftDate(today, -60);
  const vo2Start = shiftDate(today, -90);
  return [
    `为「每日看板」(mei-ri-kan-ban) 刷新 Apple Health 数据。今天是 ${today}（Asia/Shanghai）。`,
    ``,
    `请运行这四条命令（原样执行，日期已算好）：`,
    `1. /opt/hatch/bin/health-cli query metrics --provider healthkit --start-date ${start} --end-date ${today} --interval daily --fields step_count,distance_walking_running_meters,active_energy_burned_kcal,basal_energy_burned_kcal,flights_climbed,resting_hr_average_bpm,hr_average_bpm,hr_max_bpm,heart_rate_min,oxygen_saturation_average,oxygen_saturation_min,oxygen_saturation_max,headphone_audio_exposure_average,walking_speed_average,walking_step_length_average,distance_cycling_sum`,
    `2. /opt/hatch/bin/health-cli query sessions --provider healthkit --category sleep --start-date ${start} --end-date ${today}`,
    `3. /opt/hatch/bin/health-cli query sessions --provider healthkit --category workout --start-date ${workoutStart} --end-date ${today}`,
    `4. /opt/hatch/bin/health-cli query metrics --provider healthkit --start-date ${vo2Start} --end-date ${today} --interval daily --fields vo2_max`,
    ``,
    `然后调用本 artifact 的 saveHealthData action 回存，字段映射：`,
    `- coverageComplete: 只看第 1、2 条命令，两条 coverage.complete 都为 true 时才填 true，否则 false（第 3、4 条的 coverage 不算）`,
    `- metrics[]: 第 1 条每条 record 一项 {date, stepCount: step_count, distanceMeters: distance_walking_running_meters, activeKcal: active_energy_burned_kcal, basalKcal: basal_energy_burned_kcal, flights: flights_climbed, restingHr: resting_hr_average_bpm, hrAvg: hr_average_bpm, hrMax: hr_max_bpm, hrMin: heart_rate_min, oxygen: oxygen_saturation_average, oxygenMin: oxygen_saturation_min, oxygenMax: oxygen_saturation_max, headphoneDb: headphone_audio_exposure_average, walkingSpeedMps: walking_speed_average, stepLengthM: walking_step_length_average, cyclingMeters: distance_cycling_sum, recordCount: record_count}；record 里缺失的字段填 null，绝不估算或补数`,
    `- sleep[]: 第 2 条每条 record 一项 {start: start_datetime, end: end_datetime, qualityScore: quality_score, deepSec: sleep_deep_duration_sec, coreSec: sleep_core_duration_sec, remSec: sleep_rem_duration_sec, awakeSec: sleep_awake_duration_sec, unspecifiedSec: sleep_asleep_unspecified_duration_sec, efficiency: sleep_efficiency, awakenings: number_of_awakenings}；缺失填 null`,
    `- workouts[]: 第 3 条每条 record 一项 {type: workout_type, start: start_datetime, end: end_datetime, distanceMeters: distance_meters, durationSec: active_duration_sec, hrAvg: hr_average_bpm, hrMax: hr_max_bpm, energyKcal: energy_burned_kcal}；缺失填 null`,
    `- vo2Latest: 第 4 条 records 中带 vo2_max 的最后一条 {date, value: vo2_max}；一条都没有填 null`,
    ``,
    `只回存命令实际返回的数据，不要编造、不要用记忆里的旧数字。HRV、体重、血压等没有的数据不要出现在回存里。如果命令失败或无数据，也照实调用 saveHealthData 并传空数组与 coverageComplete=false 之外不要做别的。`,
  ].join("\n");
}

export const Actions = {
  getDashboard: defineAction({
    description: "读取每日看板当前数据：最新健康简报（结论/活动评价/睡眠分析/建议/异常提醒）、最近一晚睡眠、昨日活动、静息心率与血氧、近7天趋势、示例城市今日天气与穿衣建议，含部分同步标注和更新时间。",
    request: z.object({}),
    response: dashboardResponse,
    handler: async (ctx): Promise<z.infer<typeof dashboardResponse>> => {
      const snap = await loadSnapshot(ctx);
      return {
        view: buildView(snap.health, snap.weather, shanghaiToday()),
        briefing: await loadBriefing(ctx),
        healthAsOf: snap.healthAsOf,
        weatherAsOf: snap.weatherAsOf,
        healthStatus: await refreshStatus(ctx, HEALTH_KEY),
        weatherStatus: await refreshStatus(ctx, WEATHER_KEY),
      };
    },
  }),

  refreshDashboard: defineAction({
    description: "同步每日看板：重新拉取示例城市天气，并派任务重新查询 Apple Health（睡眠+活动+心率）后更新看板。每天 00:00 自动运行，页面「同步」按钮也调用它。",
    request: z.object({}),
    response: refreshResponse,
    handler: async (ctx): Promise<z.infer<typeof refreshResponse>> => {
      let weatherError: string | null = null;
      try {
        await refreshData(ctx, WEATHER_KEY, {
          label: "天气",
          fetch: (signal) => fetchWeather(signal),
          save: (data) => saveSnapshotPart(ctx, "weather", data),
        });
      } catch (e) {
        weatherError = e instanceof Error ? e.message : "天气刷新失败";
      }
      const healthStatus = await startBackgroundRefresh(ctx, HEALTH_KEY, {
        label: "健康数据",
        message: healthTaskMessage(shanghaiToday()),
        expectsAction: "saveHealthData",
        timeoutMs: 5 * 60 * 1000,
      });
      return {
        healthStatus,
        weatherStatus: await refreshStatus(ctx, WEATHER_KEY),
        weatherError,
      };
    },
  }),

  saveHealthData: defineAction({
    description: "回存 health-cli 查询到的 Apple Health 原始数据（每日指标与睡眠记录），供每日看板展示；由刷新任务调用。",
    request: healthPayloadSchema,
    response: z.object({ ok: z.literal(true) }),
    handler: async (ctx, args): Promise<{ ok: true }> => {
      await finishBackgroundRefresh(ctx, HEALTH_KEY, {
        label: "健康数据",
        data: args,
        isEmpty: (d) => d.metrics.length === 0 && d.sleep.length === 0,
        save: (data) => saveSnapshotPart(ctx, "health", data),
      });
      return { ok: true };
    },
  }),

  saveBriefing: defineAction({
    description: "写入每日健康简报并显示在看板「健康简报」板块（图示化排版，不要写大段文字）：summary 一句话结论；metrics 关键指标小卡（步数/睡眠时长/睡眠效率/静息心率等，value 带数字、status 标 good达标/low偏低/watch留意/neutral，statusLabel 如「偏低」、hint 一句小注）；activityPoints/sleepPoints 各 2-4 条短句要点（每条一行、≤60字）；suggestionItems 1-4 张建议卡（title 短标题+detail 一句话）；alert 可选异常提醒一句话。activityNote/sleepNote/suggestions 为兼容旧版的文本字段，填要点拼成的短文本即可。覆盖上一期；日期比现有简报旧的写入会被忽略。由每晚定时任务调用，不再发长文本推送。",
    request: briefingSchema,
    response: z.object({ ok: z.literal(true) }),
    handler: async (ctx, args): Promise<{ ok: true }> => {
      const db = ctx.db<typeof schema>();
      // A stale (older-date) write must not clobber a newer briefing.
      const existing = await db
        .select({ date: schema.briefing.date })
        .from(schema.briefing)
        .where(eq(schema.briefing.id, 1))
        .limit(1);
      if (existing[0] && existing[0].date > args.date) return { ok: true };
      const structured: BriefingStructured = {
        metrics: args.metrics,
        activityPoints: args.activityPoints,
        sleepPoints: args.sleepPoints,
        suggestionItems: args.suggestionItems,
      };
      const hasStructured = Object.values(structured).some(
        (v) => v != null && v.length > 0,
      );
      const values = {
        id: 1,
        date: args.date,
        summary: args.summary,
        activityNote: args.activityNote,
        sleepNote: args.sleepNote,
        suggestionsJson: JSON.stringify(args.suggestions),
        structuredJson: hasStructured ? JSON.stringify(structured) : null,
        alert: args.alert ?? null,
        updatedAt: new Date(),
      };
      await db
        .insert(schema.briefing)
        .values(values)
        .onConflictDoUpdate({ target: schema.briefing.id, set: values });
      ctx.invalidateQueries();
      return { ok: true };
    },
  }),
} satisfies ActionsModule;
```

## `drizzle/0001_initial.sql`

<!-- FILE: drizzle/0001_initial.sql -->

```sql
CREATE TABLE entries (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  text TEXT NOT NULL,
  created_at INTEGER NOT NULL
);
--> statement-breakpoint
CREATE TABLE entry_details (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  entry_id INTEGER NOT NULL,
  text TEXT NOT NULL
);
```

## `drizzle/0002_dashboard_snapshot.sql`

<!-- FILE: drizzle/0002_dashboard_snapshot.sql -->

```sql
DROP TABLE IF EXISTS entries;
--> statement-breakpoint
DROP TABLE IF EXISTS entry_details;
--> statement-breakpoint
CREATE TABLE snapshot (
  id INTEGER PRIMARY KEY,
  health_json TEXT,
  weather_json TEXT,
  health_as_of INTEGER,
  weather_as_of INTEGER
);
```

## `drizzle/0003_add_briefing_table.sql`

<!-- FILE: drizzle/0003_add_briefing_table.sql -->

```sql
CREATE TABLE briefing (
  id INTEGER PRIMARY KEY,
  date TEXT NOT NULL,
  summary TEXT NOT NULL,
  activity_note TEXT NOT NULL,
  sleep_note TEXT NOT NULL,
  suggestions_json TEXT NOT NULL,
  alert TEXT,
  updated_at INTEGER
);
```

## `drizzle/0004_briefing_structured_fields.sql`

<!-- FILE: drizzle/0004_briefing_structured_fields.sql -->

```sql
ALTER TABLE briefing ADD COLUMN structured_json TEXT;
```

## `drizzle/meta/_journal.json`

<!-- FILE: drizzle/meta/_journal.json -->

```json
{
  "version": "7",
  "dialect": "sqlite",
  "entries": [
    {
      "idx": 0,
      "version": "6",
      "when": 1797057656690,
      "tag": "0001_initial",
      "breakpoints": true
    },
    {
      "idx": 1,
      "version": "6",
      "when": 1797057656690,
      "tag": "0002_dashboard_snapshot",
      "breakpoints": true
    },
    {
      "idx": 2,
      "version": "6",
      "when": 1797092283622,
      "tag": "0003_add_briefing_table",
      "breakpoints": true
    },
    {
      "idx": 3,
      "version": "6",
      "when": 1797092545602,
      "tag": "0004_briefing_structured_fields",
      "breakpoints": true
    }
  ]
}
```

## `DATA-PLAN.md`

<!-- FILE: DATA-PLAN.md -->

```md
# Data Plan（模板版）

## 数据来源口径
- 健康数据来自使用者自己的可穿戴设备（手表等）同步到手机健康平台
  （Apple Health 或 Health Connect）后的数据，由使用者的 Muse 经
  health-cli 读取填入。示例链路：华为手表 → 华为运动健康 App →
  同步进 Apple Health → Muse 读取。模板代码默认 `--provider healthkit`
  （Apple Health）；用 Health Connect 时把 healthTaskMessage 里的
  provider 换成 `healthconnect`，界面上的「Apple Health」字样同步换掉。
- 天气来自 Open-Meteo 公开 JSON API（无 key），城市可配置：模板默认
  示例城市（`server/src/actions.ts` 的 CITY_NAME / LAT / LON，
  界面文案里的「示例城市」一并替换）。使用前必须换成自己的城市。
- 健康简报由使用者的 Muse 每晚生成，经 saveBriefing 写入，图示化展示，
  不发长文本推送。

## 刷新与存储
- refreshDashboard：天气在 action 内同步拉 Open-Meteo 落库；健康数据经
  ctx.agent.spawnTask 派任务跑 health-cli 四条命令（近 16 天每日指标、
  睡眠、近 60 天运动、近 90 天 VO2max），经 saveHealthData 回存。
- 单行快照表 snapshot 覆盖更新；刷新失败保留旧数据并标注。
  briefing 表单行存最新一期简报，旧日期写入不覆盖新简报。
- 建议每天 00:00（Asia/Shanghai）定时调 refreshDashboard；
  页面「同步」按钮手动触发同一 action。

## 展示口径（勿改）
- 部分同步必须标注阶段值；查不到写「暂无数据」，绝不编造或补数。
- 步数卡取最近一个完整日，今日步数单独标阶段值；趋势图近 7 天
  缺失渲染为断点不插值；睡眠平均按起床日落在近 7 天内的记录算，
  标注晚数与截至日。
- 异常波动：最新完整日 vs 此前最多 14 天均值（累计类指标偏离 ≥40%
  且非部分同步才判定；静息心率差 ≥8；睡眠 <6 小时或偏离均值 ≥1.5
  小时；血氧最低 <94%；耳机音量 >85 dB）。当天/数据日有运动时
  运动上主卡。
- 农历与二十四节气按天文历法实时计算（朔日+中气定月、太阳视黄经
  定节气），不用 Intl 中国历（个别年份与官方历书差一天）。
  法定放假/补班只标已公布年份（模板含 2026、2027），未公布不猜。
- 文案口径：评价看总时长与规律性，不写「早睡早起/熬夜」类措辞
  （可按使用者作息调整）。
```

## `AGENTS.md`

<!-- FILE: AGENTS.md -->

```md
# Building this web artifact

This directory is a web artifact — a TypeScript space: a React client in
`client/`, server actions in `server/src/actions.ts`, the schema in
`server/src/schema.ts`, and Drizzle SQL migrations in `drizzle/` (see
`space.json` for its runtime and slug).

Build, audit, and ship it only through the web-artifact tools your builder
instructions describe. Do not hand-edit the built bundle under
`~/workspace/ts-spaces/<slug>/.space-build/`, and do not `bun run build`:
neither publishes the artifact.

If you are not the builder subagent (for example, the main assistant landed
here), do not build from this directory. List the existing artifacts and
request a change by describing the edit — that spawns a builder to do the
work.

## This artifact's data

This artifact's data lives in `~/workspace/ts-spaces/<slug>/app.db`, managed by
the app. If you are the main agent, follow your own Artifacts instructions for
reading and changing a web artifact's records. Do not run sqlite or scripts
against `~/workspace/ts-spaces/<slug>/app.db`.
```

## `icon.webp`

<!-- FILE-BASE64: icon.webp -->

```text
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
```

# 2026-12-14 优化增补（源码包增补说明，套用优先级最高）

上方源码是上一版导出；复刻/更新时在源码基础上再套用本节，冲突处以本节为准（主要是 `client/src/theme.css` token、趋势图组件与动效层）：

- **同色系配色**：约 90% 面积同色系打底（背景/卡片/主色同一色相、靠明度分层），对比色只小面积点重点（≤10%，如异常/到期提醒），不要彩虹标签、不要多色乱跳。
- **对比度硬线**：所有正文与次要文字对背景/卡片/标签底 ≥4.5:1，大字 ≥3:1；浅色与深色两套 token 都要逐项验算（WCAG 相对亮度），不能只看浅色。同色系最容易糊：背景与字体靠明度档拉开，玻璃卡要够实、光晕不能压暗文字区，白字压渐变时渐变浅端也要 ≥4.5:1。
- **纹理进度条不强加**：点阵/条纹/颗粒等纹理进度只是可选装饰，笔记里保留 ≠ 塞进每个空间；与空间整体风格不适配就用纯色进度，只留动效。
- 雾蓝同色系打底、陶土只点异常；深浅 token 明度档拉开，Widget 同步。
- **波纹（Material Ripple）**：从手指按下位置扩散，透明度 0.25 渐隐，0.6 秒，松手继续扩散完不截断。
- **复选框（Checkbox Draw）**：对勾 stroke 一笔画 0.35 秒 ease-out，背景同步填充；取消时倒描收回。
- **按压回弹**：scale 0.94，弹簧刚度 260、阻尼 18；点赞类放大 1.25 迸发 6 粒子 0.4 秒；加载转圈 ≤1.2 秒一圈；开关滑动 0.3 秒带轻微过冲。
- **收纳展开**：一个按钮展开一整排子操作（如 + 号展开新增/同步），展开/收起同曲线、子项错峰入场，不跳变。
- **悬浮导航**：底部悬浮胶囊导航，选中胶囊滑动跟随，内容区留安全边距不被遮挡。
- 动效只服务反馈：不挡字、不改布局尺寸、不让数字滚动（金额/指标切换直接到位）。
- 点睡眠/步数/心率卡只重播对应趋势图（动画 key 只绑各自选中态），另两张不动。
- 趋势图 Tooltip `cursor={false}`（柱状+折线），点某天只弹气泡、无灰色整列高亮。
