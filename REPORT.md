# SKILL 测试报告

## 881fae83919e99030542e3bffbcb60b76ddcb2b7

```
.
├── SKILL.md # test-skill-monorepo
└── skills/
    └── test-skill-monorepo-1/
        └── SKILL.md # test-skill-monorepo-1
```

### `npx skills add -l moeshin/test-skill-monorepo#881fae83919e99030542e3bffbcb60b76ddcb2b7`

识别到 1 个 skill：`test-skill-monorepo`（根目录）。

未识别到 `skills/test-skill-monorepo-1/SKILL.md` 中的 `test-skill-monorepo-1`。

```
◇  Found 1 skill
◇  Available Skills
◇    test-skill-monorepo
◇      Test test-skill-monorepo
└  Use --skill <name> to install specific skills
```

### `npx skills add -l moeshin/test-skill-monorepo#881fae83919e99030542e3bffbcb60b76ddcb2b7 --skill test-skill-monorepo-1`

追加 `--skill test-skill-monorepo-1` 后识别到 2 个 skill：`test-skill-monorepo`、`test-skill-monorepo-1`。

```
◇  Found 2 skills
◇  Available Skills
◇    test-skill-monorepo
◇      Test test-skill-monorepo
◇    test-skill-monorepo-1
◇      Test test-skill-monorepo-1
└  Use --skill <name> to install specific skills
```

## 3cdb493f6b14c7515185c0469cac0d75417b899a

```
.
└── SKILL.md # test-skill-monorepo
```

### `npx skills add -l moeshin/test-skill-monorepo#3cdb493f6b14c7515185c0469cac0d75417b899a`

识别到 1 个 skill：`test-skill-monorepo`（根目录）。

```
◇  Found 1 skill
◇  Available Skills
◇    test-skill-monorepo
◇      Test test-skill-monorepo
└  Use --skill <name> to install specific skills
```

### `gh skill install moeshin/test-skill-monorepo --pin 3cdb493f6b14c7515185c0469cac0d75417b899a`

未识别到任何 skill：

```
Resolving version...
Using ref 3cdb493f6b14c7515185c0469cac0d75417b899a (3cdb493f)
Discovering skills...
no skills found in moeshin/test-skill-monorepo
  Expected skills in skills/*/SKILL.md, skills/{scope}/*/SKILL.md,
  {prefix}/skills/*/SKILL.md, {prefix}/skills/{scope}/*/SKILL.md,
  */SKILL.md, or plugins/*/skills/*/SKILL.md
  This repository may be a curated list rather than a skills publisher
```

## f4679f5255a609937936d8430bdbaebd00a75bbc

```
.
├── SKILL.md # test-skill-monorepo
└── skills/
    ├── test-skill-monorepo-1/
    │   └── SKILL.md # test-skill-monorepo-1
    └── test-skill-monorepo-2/
        └── SKILL.md # test-skill-monorepo-2
```

### `npx skills add -l moeshin/test-skill-monorepo#f4679f5255a609937936d8430bdbaebd00a75bbc`

识别到 1 个 skill：`test-skill-monorepo`（根目录）。

未识别到 `test-skill-monorepo-1`、`test-skill-monorepo-2`。

```
◇  Found 1 skill
◇  Available Skills
◇    test-skill-monorepo
◇      Test test-skill-monorepo
└  Use --skill <name> to install specific skills
```

### `npx skills add -l moeshin/test-skill-monorepo#f4679f5255a609937936d8430bdbaebd00a75bbc --skill test-skill-monorepo-1`

追加 `--skill test-skill-monorepo-1` 后识别到 3 个 skill：`test-skill-monorepo`、`test-skill-monorepo-1`、`test-skill-monorepo-2`。

```
◇  Found 3 skills
◇  Available Skills
◇    test-skill-monorepo
◇      Test test-skill-monorepo
◇    test-skill-monorepo-1
◇      Test test-skill-monorepo-1
◇    test-skill-monorepo-2
◇      Test test-skill-monorepo-2
└  Use --skill <name> to install specific skills
```

### `gh skill install moeshin/test-skill-monorepo --pin f4679f5255a609937936d8430bdbaebd00a75bbc`

识别到 2 个 skill：`test-skill-monorepo-1`、`test-skill-monorepo-2`（`skills/*`）。

未识别到根目录的 `test-skill-monorepo`。

```
Resolving version...
Using ref f4679f5255a609937936d8430bdbaebd00a75bbc (f4679f52)
Discovering skills...
Fetching skill info...
? Select skill(s) to install:  [Use arrows to move, space to select, <right> to all, <left> to none, type to filter]
> [ ]  Search
  [ ]  test-skill-monorepo-1 - Test test-skill-monorepo-1
  [ ]  test-skill-monorepo-2 - Test test-skill-monorepo-2
  [ ]  (all skills)
```

## c51be9d07c7efcc5e16241e058e106770a887676

```
.
├── SKILL.md # test-skill-monorepo
└── sub/
    ├── test-skill-monorepo-1/
    │   └── SKILL.md # test-skill-monorepo-1
    └── test-skill-monorepo-2/
        └── SKILL.md # test-skill-monorepo-2
```

### `npx skills add -l moeshin/test-skill-monorepo#c51be9d07c7efcc5e16241e058e106770a887676`

识别到 1 个 skill：`test-skill-monorepo`（根目录）。

未识别到 `test-skill-monorepo-1`、`test-skill-monorepo-2`。

```
◇  Found 1 skill
◇  Available Skills
◇    test-skill-monorepo
◇      Test test-skill-monorepo
└  Use --skill <name> to install specific skills
```

### `npx skills add -l moeshin/test-skill-monorepo#c51be9d07c7efcc5e16241e058e106770a887676 --skill test-skill-monorepo-1`

追加 `--skill test-skill-monorepo-1` 后识别到 3 个 skill：`test-skill-monorepo`、`test-skill-monorepo-1`、`test-skill-monorepo-2`。

```
◇  Found 3 skills
◇  Available Skills
◇    test-skill-monorepo
◇      Test test-skill-monorepo
◇    test-skill-monorepo-1
◇      Test test-skill-monorepo-1
◇    test-skill-monorepo-2
◇      Test test-skill-monorepo-2
└  Use --skill <name> to install specific skills
```

### `gh skill install moeshin/test-skill-monorepo --pin c51be9d07c7efcc5e16241e058e106770a887676`

未识别到任何 skill：

```
Resolving version...
Using ref c51be9d07c7efcc5e16241e058e106770a887676 (c51be9d0)
Discovering skills...
no skills found in moeshin/test-skill-monorepo
  Expected skills in skills/*/SKILL.md, skills/{scope}/*/SKILL.md,
  {prefix}/skills/*/SKILL.md, {prefix}/skills/{scope}/*/SKILL.md,
  */SKILL.md, or plugins/*/skills/*/SKILL.md
  This repository may be a curated list rather than a skills publisher
```

## 00d8afda2cb3ec9cc0c196acc7fbf3c6ddb52f8f

```
.
├── SKILL.md # test-skill-monorepo
├── test-skill-monorepo-1/
│   └── SKILL.md # test-skill-monorepo-1
└── test-skill-monorepo-2/
    └── SKILL.md # test-skill-monorepo-2
```

### `npx skills add -l moeshin/test-skill-monorepo#00d8afda2cb3ec9cc0c196acc7fbf3c6ddb52f8f`

识别到 1 个 skill：`test-skill-monorepo`（根目录）。

未识别到 `test-skill-monorepo-1`、`test-skill-monorepo-2`。

```
◇  Found 1 skill
◇  Available Skills
◇    test-skill-monorepo
◇      Test test-skill-monorepo
└  Use --skill <name> to install specific skills
```

### `npx skills add -l moeshin/test-skill-monorepo#00d8afda2cb3ec9cc0c196acc7fbf3c6ddb52f8f --skill test-skill-monorepo-1`

追加 `--skill test-skill-monorepo-1` 后识别到 3 个 skill：`test-skill-monorepo`、`test-skill-monorepo-1`、`test-skill-monorepo-2`。

```
◇  Found 3 skills
◇  Available Skills
◇    test-skill-monorepo
◇      Test test-skill-monorepo
◇    test-skill-monorepo-1
◇      Test test-skill-monorepo-1
◇    test-skill-monorepo-2
◇      Test test-skill-monorepo-2
└  Use --skill <name> to install specific skills
```

### `gh skill install moeshin/test-skill-monorepo --pin 00d8afda2cb3ec9cc0c196acc7fbf3c6ddb52f8f`

识别到 2 个 skill：`test-skill-monorepo-1`、`test-skill-monorepo-2`（`[root]`）。

未识别到根目录的 `test-skill-monorepo`。

```
Resolving version...
Using ref 00d8afda2cb3ec9cc0c196acc7fbf3c6ddb52f8f (00d8afda)
Discovering skills...
Note: found 2 skill(s) at the repository root
Fetching skill info...
? Select skill(s) to install:  [Use arrows to move, space to select, <right> to all, <left> to none, type to filter]
> [ ]  Search
  [ ]  [root] test-skill-monorepo-1 - Test test-skill-monorepo-1
  [ ]  [root] test-skill-monorepo-2 - Test test-skill-monorepo-2
  [ ]  (all skills)
```
