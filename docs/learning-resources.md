# 学习资料 / Learning resources

先用官方页面建立账号、熟悉模拟器，再用公开的 C++ 材料补语法，最后读 NASA 对 Astrobee 的介绍。2027 游戏手册还没有发布。下面凡是 SPHERES 时期的教程，都只当作编程练习，不当作本赛季规则。

核对日期：2026-11-29。打不开的链接先用 Google 账号登录 [zerorobotics.mit.edu](https://zerorobotics.mit.edu/) 再试。

Use the official pages to create accounts and learn the simulator, a public C++ tutorial for syntax, and NASA’s Astrobee overview for background. The 2027 game manual is not published. SPHERES-era tutorials below are programming practice, not this season’s rules.

Checked 2026-11-29. If a Zero Robotics link returns 401, sign in with Google and try again.

## 中文

### 本赛季先看这些

| 资料 | 链接 | 说明 |
| --- | --- | --- |
| 项目介绍 | <https://www.zerorobotics.mit.edu/what-is-zr/> | 免费、浏览器参赛、高中组用文本写代码、9–12 年级、成年负责人 |
| 2027 赛季公告 | <https://zerorobotics.mit.edu/announcements/87/> | 报名截止 2026-12-16；线上赛季 2027-01-11 至 2027-02-12；决赛计划 2027-02-19 |
| 2027 高中赛赛事页 | <https://zerorobotics.mit.edu/tournaments/46/> | 与公告同一段欢迎辞。游戏手册：**TBD** |
| Media Lab 活动页 | <https://www.media.mit.edu/events/zero-robotics-2027-high-school-program-registration-is-open/> | 报名日期，并称本届为 Asteroid-Bee。ZR 赛事页没有发布对应规则 |
| 报名表 | <https://zerorobotics.mit.edu/forms/5/public> | 先登录。未登录时返回 401 |
| 联系 | <https://zerorobotics.mit.edu/contact-us/> | 一般问题用站内论坛；私人问题或无法登录时写 [zerorobotics@mit.edu](mailto:zerorobotics@mit.edu) |
| 历史 | <https://zerorobotics.mit.edu/history/> | 项目 2009 年始于 MIT。页面里的旧主办单位名单不要当成 2027 的主办方。本届公告写的主办方是 Media Lab 的 Space Enabled |

Space Enabled 课题组：<https://www.media.mit.edu/groups/space-enabled/overview/>

### 官方教程：网站、IDE、C++ 练习

教程目录：<https://zerorobotics.mit.edu/tutorials/>

目录写明教程应按顺序做。高中组写文本代码。初中暑期项目用积木，材料在 <https://zerorobotics.mit.edu/ms/tutorials/>，其中一份教程明确说要学习 C++。初中页面只在需要图形编辑器或额外的数学物理练习时再看，它不是 2027 高中赛规则。

登录后的互动课（<https://zerorobotics.mit.edu/tutorials/interactive/>）和论坛（<https://zerorobotics.mit.edu/forum/>）在未登录时返回 401。

下面的 PDF 于 2026-11-29 可以打开。它们介绍的是 ZR IDE 和早期 SPHERES 卫星接口（例如 `api.setPositionTarget`）。2026 高中赛已经使用另一套按游戏划分的函数。在 2027 手册发布之前，不要把这些函数写进比赛策略。

| 顺序 | 教程 | 用来做什么 |
| --- | --- | --- |
| 1 | [Create an Account](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/CreateAccount.pdf) | 注册网站账号 |
| 2 | [Invite Students to Your Team](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/InviteTeam.pdf) | 负责人邀请队员 |
| 3 | [Getting to Know the ZR IDE](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/GettingToKnowZR_IDE.pdf) | 认识浏览器编程环境 |
| 4 | [Introduction to Game Mode](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/IntroGameMode.pdf) | 选择游戏模式并对照标准程序测试 |
| 5 | [Variables, Arrays, and setPositionTarget](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/VariablesandArrays.pdf) | 变量、数组、编译、模拟。接口是 SPHERES 时期的 |
| 6 | [Conditionals: if-then](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/Conditionals_IfThen.pdf) | 条件语句 |
| 7 | [For loops](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/ForLoops.pdf) | 循环 |
| 8 | [Creating functions](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/CreatingFunctions.pdf) | 把代码拆成函数 |
| 9 | [Intro to physics](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/IntroToPhysics.pdf) | 失重环境下的平动和转动，概念介绍 |
| 参考 | [ZR User API (2017)](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/ZR_user_API_2017.pdf) | 旧的通用控制函数。不是 2027 API |
| 参考 | [Submit code](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/SubmitCode.pdf) | 旧的提交步骤。2027 提交流程是否相同：**TBD** |

目录里还有姿态、速度、力和坐标的后续教程，需要时从教程索引继续往下做。

### C++ 基础

高中组官方要求用文本写代码。已经公布的 IDE 教程使用 C++ 写法（`float`、`void`、分号、函数）。2027 编译器和游戏 API 是否仍是这一套，手册发布前是 **TBD**。

与比赛无关的语法练习：

- 英文，从变量讲到类：<https://www.learncpp.com/>
- 英文，较短的 C++ 教程：<https://cplusplus.com/doc/tutorial/>
- 中文，语法目录：<https://www.runoob.com/cplusplus/cpp-tutorial.html>

这三份都不是 Zero Robotics 教材，也不是本赛季 API。练习重点是：类型、数组、`if` / `else`、`for` 与 `while`、函数、以及把一次决策写成一小段可重复调用的代码。比赛程序要在没有玩家操作的循环里自己做决定。

### Astrobee 背景

比赛机器人是 NASA 的 Astrobee，不是队伍自己要制造的硬件。

| 资料 | 链接 | 可以确认的事实 |
| --- | --- | --- |
| NASA Ames 介绍 | <https://www.nasa.gov/ames/astrobee/> | 三台立方体自由飞行机器人，名字是 Honey、Queen、Bumble；电风扇推进；摄像头和传感器导航；可抓握扶手；用于空间站内的研究与辅助工作。2019 年运抵 ISS。Astrobee 接替更早的 SPHERES |
| 赛事页给出的同一链接 | <https://www.nasa.gov/ames/astrobee/> | 2027 赛事页直接链到这篇 NASA 介绍 |
| NASA 飞行软件仓库 | <https://github.com/nasa/astrobee> | Astrobee 在轨软件和它自己的模拟器，主要是 C++。这不是 Zero Robotics 的比赛 IDE，不要把它当成要提交的项目 |

Media Lab 活动页还写道：Astrobee 由 NASA 艾姆斯研究中心设计建造，用作空间站内的机器人试验平台。更细的尺寸、推进和质量数字，以 NASA 页面为准，本仓库不另抄一份，避免和 NASA 后来的更新不一致。

### 不要当成 2027 规则的材料

- **2027 游戏手册和 API：TBD。** 截至核对日，`/tournaments/46/` 的说明页没有手册。
- Media Lab 活动页把本届称为 **Asteroid-Bee**。同名的 2026 初中暑期游戏有另一本手册。名字相同不等于规则相同。写策略之前以 2027 高中赛手册为准。
- 2017 年 ZR User API、SPHERES 教程和 `nasa/astrobee` 源码都不是本赛季提交接口。
- 决赛是否在 ISS 真机上运行、是否需要出行：公告未写，**TBD**。见 [timeline.md](timeline.md)。

---

## English

### Read these for this season

| Resource | Link | What it establishes |
| --- | --- | --- |
| Program overview | <https://www.zerorobotics.mit.edu/what-is-zr/> | Free, browser-based, high school writes text, grades 9–12, adult team lead |
| 2027 announcement | <https://zerorobotics.mit.edu/announcements/87/> | Register by 2026-12-16; online season 2027-01-11 to 2027-02-12; finals planned 2027-02-19 |
| 2027 high-school tournament | <https://zerorobotics.mit.edu/tournaments/46/> | Same welcome text as the announcement. Game manual: **TBD** |
| Media Lab event | <https://www.media.mit.edu/events/zero-robotics-2027-high-school-program-registration-is-open/> | Registration window, and the title Asteroid-Bee. The ZR tournament page has not published matching rules |
| Registration form | <https://zerorobotics.mit.edu/forms/5/public> | Sign in first. Logged-out requests return 401 |
| Contact | <https://zerorobotics.mit.edu/contact-us/> | Forum for ordinary questions; [zerorobotics@mit.edu](mailto:zerorobotics@mit.edu) for private questions or login problems |
| History | <https://zerorobotics.mit.edu/history/> | The program started at MIT in 2009. Do not treat the older sponsor list on that page as the 2027 host. The announcement says Space Enabled at the Media Lab hosts this tournament |

Space Enabled group: <https://www.media.mit.edu/groups/space-enabled/overview/>

### Official tutorials: site, IDE, and C++ practice

Tutorial index: <https://zerorobotics.mit.edu/tutorials/>

The index says to follow the programming tutorials in order. High-school teams write text. The middle-school summer program uses blocks; its pages are at <https://zerorobotics.mit.edu/ms/tutorials/>, and one of those tutorials states that students learn C++. Use the middle-school pages only for the graphical editor or extra math and physics. They are not the 2027 high-school rules.

The interactive lessons (<https://zerorobotics.mit.edu/tutorials/interactive/>) and the forum (<https://zerorobotics.mit.edu/forum/>) return 401 until you sign in.

The PDFs below opened on 2026-11-29. They document the ZR IDE and the earlier SPHERES satellite API (for example `api.setPositionTarget`). The 2026 high-school game already used a different, game-specific set of functions. Do not build a 2027 strategy on these calls before the 2027 manual exists.

| Order | Tutorial | Use it for |
| --- | --- | --- |
| 1 | [Create an Account](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/CreateAccount.pdf) | Create a website account |
| 2 | [Invite Students to Your Team](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/InviteTeam.pdf) | Team lead invites members |
| 3 | [Getting to Know the ZR IDE](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/GettingToKnowZR_IDE.pdf) | The browser programming environment |
| 4 | [Introduction to Game Mode](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/IntroGameMode.pdf) | Pick a game mode and test against a standard player |
| 5 | [Variables, Arrays, and setPositionTarget](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/VariablesandArrays.pdf) | Variables, arrays, compile, simulate. SPHERES-era API |
| 6 | [Conditionals: if-then](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/Conditionals_IfThen.pdf) | Conditional statements |
| 7 | [For loops](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/ForLoops.pdf) | Loops |
| 8 | [Creating functions](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/CreatingFunctions.pdf) | Split code into functions |
| 9 | [Intro to physics](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/IntroToPhysics.pdf) | Translation and rotation in weightlessness, as concepts |
| Reference | [ZR User API (2017)](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/ZR_user_API_2017.pdf) | Old generic control functions. Not the 2027 API |
| Reference | [Submit code](https://d1bomxhyt3btnq.cloudfront.net/docs/tutorials/SubmitCode.pdf) | Older submission steps. Whether 2027 matches them: **TBD** |

The index continues with attitude, velocity, force, and coordinate tutorials. Continue there when the team is ready.

### C++ basics

The high-school program has students write code as text. The published IDE tutorials use C++ syntax (`float`, `void`, semicolons, functions). Whether the 2027 compiler and game API are still that setup is **TBD** until the manual is published.

Syntax practice that is not part of the competition:

- English, from variables through classes: <https://www.learncpp.com/>
- English, a shorter C++ tutorial: <https://cplusplus.com/doc/tutorial/>
- Chinese syntax notes: <https://www.runoob.com/cplusplus/cpp-tutorial.html>

None of the three is a Zero Robotics textbook or this season’s API. The useful subset is types, arrays, `if` / `else`, `for` and `while`, functions, and turning one decision into a small function the program can call again. Match code has to choose what to do inside a loop, with no player at the controls.

### Astrobee background

The competition robot is NASA’s Astrobee. Teams do not build the hardware.

| Resource | Link | Facts it supports |
| --- | --- | --- |
| NASA Ames overview | <https://www.nasa.gov/ames/astrobee/> | Three cube-shaped free-flying robots named Honey, Queen, and Bumble; electric-fan propulsion; cameras and sensors for navigation; a perching arm; research and helper tasks inside the station. Delivered to the ISS in 2019. Astrobee follows the earlier SPHERES satellites |
| Same link from the tournament page | <https://www.nasa.gov/ames/astrobee/> | The 2027 tournament page links to this NASA overview |
| NASA flight-software repo | <https://github.com/nasa/astrobee> | Onboard software and NASA’s own simulator, mostly C++. This is not the Zero Robotics competition IDE and not the project teams submit |

The Media Lab event page adds that NASA’s Ames Research Center designed and built Astrobee as a robotics testbed inside the station. For dimensions, propulsion, and mass, use the NASA page rather than a second copy in this repo, so later NASA edits are not frozen here incorrectly.

### Do not treat these as 2027 rules

- **2027 game manual and API: TBD.** On the day these notes were checked, `/tournaments/46/` had no manual.
- The Media Lab event calls this tournament **Asteroid-Bee**. A 2026 middle-school summer game used that name and has its own manual. The shared name is not shared rules. Wait for the 2027 high-school manual.
- The 2017 ZR User API, the SPHERES tutorials, and the `nasa/astrobee` source tree are not this season’s submission API.
- Whether finals run on a real Astrobee on the ISS, and whether travel is required, are not in the announcement. Both are **TBD**. See [timeline.md](timeline.md).
