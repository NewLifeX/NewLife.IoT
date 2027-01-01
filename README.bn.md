# NewLife.IoT — IoT স্ট্যান্ডার্ড লাইব্রেরি &nbsp;🌐

![GitHub top language](https://img.shields.io/github/languages/top/newlifex/newlife.iot?logo=github)
![GitHub License](https://img.shields.io/github/license/newlifex/newlife.iot?logo=github)
![Nuget Downloads](https://img.shields.io/nuget/dt/newlife.iot?logo=nuget)
![Nuget](https://img.shields.io/nuget/v/newlife.iot?logo=nuget)
![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/newlife.iot?label=dev%20nuget&logo=nuget)
[![test](https://github.com/NewLifeX/NewLife.IoT/actions/workflows/test.yml/badge.svg?branch=master)](https://github.com/NewLifeX/NewLife.IoT/actions/workflows/test.yml)
[![NativeAOT](https://github.com/NewLifeX/NewLife.IoT/actions/workflows/aot.yml/badge.svg?branch=master)](https://github.com/NewLifeX/NewLife.IoT/actions/workflows/aot.yml)
![TFM](https://img.shields.io/badge/TFM-9%20%28net45%20%E2%86%92%20net11.0%29-512BD4?logo=dotnet)
![locales](https://img.shields.io/badge/locales-31-2ea44f?logo=dotnet)
[![platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Android%20%7C%20iOS-blue)](Doc/架构设计.md#14-平台与指令集支持矩阵)
[![arch](https://img.shields.io/badge/arch-x64%20%7C%20x86%20%7C%20arm64%20%7C%20arm%20%7C%20loongarch64%20%7C%20riscv64%20%7C%20s390x-orange)](Doc/架构设计.md#14-平台与指令集支持矩阵)
[![contributors](https://img.shields.io/github/contributors/newlifex/newlife.iot?logo=github)](https://github.com/NewLifeX/NewLife.IoT/graphs/contributors)

<!-- lang:start -->
🌐 [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Italiano](README.it.md) | [Nederlands](README.nl.md) | [Polski](README.pl.md) | [Türkçe](README.tr.md) | [Bahasa Indonesia](README.id.md) | [فارسی](README.fa.md) | [한국어](README.ko.md) | [Tiếng Việt](README.vi.md) | [العربية](README.ar.md) | [ไทย](README.th.md) | [Bahasa Melayu](README.ms.md) | [हिन्दी](README.hi.md)
<!-- lang:end -->

---

**NewLife.IoT** হল IoT স্ট্যান্ডার্ড লাইব্রেরি — IoT ক্ষেত্রের জন্য একীভূত যোগাযোগ প্রোটোকল চুক্তি সংজ্ঞায়িত করে। **কোনো কংক্রিট প্রোটোকল বাস্তবায়ন নেই।**

| প্ল্যাটফর্ম | ড্রাইভার | মূল ডিজাইন |
|:---|:---|:---|
| `IDriver`/`INode`/`IDevice` — সব হার্ডওয়্যারের জন্য এক API | `DriverBase` বাস্তবায়ন | Async-first `Task<T>` + `CancellationToken` |
| Stardust, ZeroIoT, FIoT | NewLife.Modbus, Siemens, OPC-UA | `ReadResult` (Quality/Timestamp), `WriteResult` struct |
| `ThingSpec` — বৈশিষ্ট্য/ইভেন্ট/পরিষেবা | `ITransport` — সিরিয়াল/TCP/UDP/HTTP | শূন্য-বরাদ্দ ডায়াগনস্টিক্স |

| উৎস | NuGet | নথি |
|--------|-------|------|
| [GitHub](https://github.com/NewLifeX/NewLife.IoT) | [NewLife.IoT](https://www.nuget.org/packages/NewLife.IoT) | [প্রয়োজনীয়তা](Doc/需求文档.md) · [বৈশিষ্ট্য](Doc/功能清单.md) · [স্থাপত্য](Doc/架构设计.md) |

**রানটাইম সক্ষমতা**: 31টি ভাষায় স্থানীয়করণ (NewLife.Core শব্দভাণ্ডারের সাথে সমন্বিত) · ইনস্ট্যান্স-প্রিফিক্স লগিং · NativeAOT যাচাইকৃত (20টি দৃশ্যপট, Windows/Linux/macOS) · 9টি লক্ষ্য ফ্রেমওয়ার্ক (net45 → net11.0)।

---

## ইকোসিস্টেম ম্যাপ

NewLife ইকোসিস্টেম নির্ভরতার ভিত্তিতে স্তরবিন্যস্ত; প্রতিটি প্রজেক্টের স্বতন্ত্র সংস্করণ ও স্বাধীন রিলিজ। নিচের মানচিত্রটি সব NewLife রিপোজিটরিতে হুবহু একই; প্রতিটি প্রজেক্ট তার কোড রিপোজিটরি ও সংশ্লিষ্ট NuGet প্যাকেজে সংযুক্ত।

| প্রজেক্ট | এক লাইনে পরিচিতি | ডাউনলোড |
| --- | --- | --- |
| **মূল ভিত্তি** | | |
| [NewLife.Core](https://github.com/NewLifeX/X) | NewLife ইকোসিস্টেমের ভিত্তি কোর লাইব্রেরি: লগিং, কনফিগারেশন, ক্যাশ, নেটওয়ার্ক, সিরিয়ালাইজেশন, সময়ভিত্তিক শিডিউলিং ও APM ট্রেসিং একীভূতভাবে দেয়, উচ্চ কর্মক্ষমতার সাথে কম মেমরি বরাদ্দও বজায় রাখে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Core?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Core) |
| [NewLife.XCode](https://github.com/NewLifeX/NewLife.XCode) | উচ্চ-কর্মক্ষমতা .NET ডেটা মিডলওয়্যার: বহুস্তরীয় ক্যাশ, স্বয়ংক্রিয় টেবিল ও ডেটাবেস শার্ডিং এবং স্ট্রংলি টাইপড কোয়েরি দিয়ে একক টেবিলে শতকোটি সারি সামলায়, আর কয়েক ডজন ধরনের ডেটাবেসের সাথে কাজ করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.XCode?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.XCode) |
| [NewLife.Net](https://github.com/NewLifeX/NewLife.Net) | উচ্চ-কর্মক্ষমতা .NET নেটওয়ার্ক যোগাযোগ লাইব্রেরি: TCP/UDP ও SRMP প্রোটোকল সমর্থন করে; একক মেশিনে পরীক্ষায় 1.77 মিলিয়ন pps ও 4 মিলিয়ন দীর্ঘ সংযোগ। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Net?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Net) |
| [NewLife.Remoting](https://github.com/NewLifeX/NewLife.Remoting) | একীভূত .NET রিমোট যোগাযোগ ফ্রেমওয়ার্ক: SRMP, HTTP ও WebSocket-এর মাধ্যমে RPC, স্ট্রিমিং পুশ, ডিভাইস নির্দেশ পাঠানো ও স্বয়ংক্রিয় আপডেট চালায়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Remoting?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Remoting) |
| [NewLife.Agent](https://github.com/NewLifeX/NewLife.Agent) | দীর্ঘসময় চলা .NET অ্যাপ্লিকেশনের জন্য ক্রস-প্ল্যাটফর্ম সার্ভিস ফ্রেমওয়ার্ক: প্রোগ্রামকে সিস্টেম সার্ভিস হিসেবে ইনস্টল করে এবং চালু-বন্ধ, পর্যবেক্ষণ, পুনরায় চালু ও স্ব-নিরাময় সুবিধা একসাথে দেয়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Agent?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Agent) |
| [NewLife.Templates](https://github.com/NewLifeX/NewLife.Zero) | NewLife প্রজেক্টের dotnet new টেমপ্লেট সংগ্রহ: অ্যাডমিন ব্যাকএন্ড, WebApi, ডেটা লেয়ার, ব্যাকগ্রাউন্ড কাজ, সিস্টেম ডেমন ও নেটওয়ার্ক পরিষেবা কভার করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Templates?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Templates) |
| **ডেটা স্টোরেজ ও মেসেজিং** | | |
| [NewLife.Redis](https://github.com/NewLifeX/NewLife.Redis) | উচ্চ-কর্মক্ষমতা .NET Redis ক্লায়েন্ট: মাইক্রোসেকেন্ড-স্তরের লেটেন্সি, অন্তর্নির্মিত কানেকশন পুল ও মেসেজ কিউ, এবং Alibaba Cloud, Tencent Cloud ও Huawei Cloud Redis-এর সাথে সামঞ্জস্যপূর্ণ। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Redis?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Redis) |
| [NewLife.RocketMQ](https://github.com/NewLifeX/NewLife.RocketMQ) | সম্পূর্ণ ম্যানেজড .NET RocketMQ ক্লায়েন্ট: Remoting ও gRPC দুই প্রোটোকলেই সংযোগ সমর্থন করে, কোনো তৃতীয় পক্ষের নির্ভরতা ছাড়াই Apache RocketMQ ও একাধিক ক্লাউড মেসেজ কিউয়ের সাথে কাজ করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.RocketMQ?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.RocketMQ) |
| [NewLife.MQTT](https://github.com/NewLifeX/NewLife.MQTT) | তৃতীয় পক্ষের নির্ভরতা ছাড়াই MQTT প্রোটোকলের বাস্তবায়ন: একই প্যাকেজে ক্লায়েন্ট ও Broker, 3.1 থেকে 5.0 পর্যন্ত সমর্থন, সাথে অন্তর্নির্মিত ক্লাস্টার, ব্রিজিং ও রুল ইঞ্জিন। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.MQTT?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.MQTT) |
| [NewLife.NovaDb](https://github.com/NewLifeX/NewLife.NovaDb) | খাঁটি C# হাইব্রিড ডেটাবেস: এমবেডেড ও নেটওয়ার্ক—দুই মোডেই চলে; এক ইঞ্জিনে রিলেশনাল, টাইম-সিরিজ, মেসেজ কিউ ও কী-ভ্যালু স্টোরেজ মিলিয়ে দেয়, আর ফোল্ডার কপি করেই ব্যাকআপ ও মাইগ্রেশন করা যায়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.NovaDb?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.NovaDb) |
| [NewLife.MySql](https://github.com/NewLifeX/NewLife.MySql) | খাঁটি C#-এ লেখা, কোনো তৃতীয় পক্ষের নির্ভরতা ছাড়া MySQL ADO.NET ড্রাইভার: পাইপলাইনভিত্তিক ব্যাচ রাইট ও পূর্ণাঙ্গ অ্যাসিনক্রোনাস প্রবাহে থ্রুপুট বাড়ায়, XCode ও EF সমর্থন করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.MySql?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.MySql) |
| [NewLife.TDengine](https://github.com/NewLifeX/NewLife.TDengine) | খাঁটি C# TDengine ADO.NET ড্রাইভার: ঠিকানা অনুযায়ী স্বয়ংক্রিয়ভাবে REST, WebSocket বা নেটিভ RPC বেছে নেয়; প্রথম দুটির জন্য স্থানীয় ডায়নামিক লাইব্রেরির প্রয়োজন নেই। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.TDengine?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.TDengine) |
| [NewLife.Presto](https://github.com/NewLifeX/NewLife.Presto) | খাঁটি C#-এ লেখা, কোনো তৃতীয় পক্ষের নির্ভরতা ছাড়া ADO.NET ড্রাইভার: একটি প্যাকেজই PrestoDB ও Trino-কে সমর্থন করে, XCode-এর সাথে অগ্রাধিকারভিত্তিতে খাপ খায় এবং রিড-ওনলি EF Core/EF6 সমর্থন করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Presto?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Presto) |
| **Web ও বিতরণকৃত** | | |
| [NewLife.Cube](https://github.com/NewLifeX/NewLife.Cube) | .NET-এর জন্য দ্রুত অ্যাডমিন ব্যাকএন্ড তৈরির ভিত্তি: শুধু এনটিটি সংজ্ঞায়িত করলেই ব্যবহারকারীর অনুমতি ও স্ট্যান্ডার্ড API-সহ ম্যানেজমেন্ট ব্যাকএন্ড পাওয়া যায়; SSO, OAuth সার্ভার ও মাল্টি-টেন্যান্ট সুবিধা অন্তর্নির্মিত। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Cube?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Cube) |
| [NewLife.Cube.Vue](https://github.com/NewLifeX/NewLife.Cube/tree/master/NewLife.Cube.Vue) | কিউবের Vue 3 + Element Plus ফ্রন্টএন্ড স্কিন: ব্যাকএন্ডে কন্ট্রোলার ও ফিল্ড মেটাডেটা সংজ্ঞায়িত করলেই ব্যবহারযোগ্য CRUD পৃষ্ঠা পাওয়া যায়; আংশিক ওভাররাইড ও মাইক্রো-ফ্রন্টএন্ড সংযোজন সমর্থন করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Cube.Vue?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Cube.Vue) |
| [NewLife.Cube.React](https://github.com/NewLifeX/NewLife.Cube.React) | কিউবের React 19 + Ant Design 6 ফ্রন্টএন্ড স্কিন: ব্যাকএন্ডের ফিল্ড মেটাডেটা অনুযায়ী তালিকা ও ফর্ম তৈরি করে; NewLife.Cube-এর সাথে প্যাকেজ যোগ করলেই সম্পূর্ণ ম্যানেজমেন্ট ব্যাকএন্ড পাওয়া যায়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Cube.React?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Cube.React) |
| [Stardust](https://github.com/NewLifeX/Stardust) | বিতরণকৃত অ্যাপ্লিকেশনের রেজিস্ট্রি ও ডিসকভারি, কনফিগারেশন, পর্যবেক্ষণ, রিলিজ ও গেটওয়ে একই প্ল্যাটফর্মে এনে দেয়; অ্যাপ্লিকেশনে মাত্র দুই লাইন কোড যোগ করে ও নোডে একটি এজেন্ট বসিয়েই যুক্ত হওয়া যায়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Stardust?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Stardust) |
| [AntJob](https://github.com/NewLifeX/AntJob) | খাঁটি .NET-ভিত্তিক বিতরণকৃত টাস্ক শিডিউলিং ও রিয়েল-টাইম ডেটা কম্পিউটিং প্ল্যাটফর্ম: বড় কাজকে সমান্তরাল শার্ডে ভাগ করে, ব্যর্থ হলে স্বয়ংক্রিয়ভাবে পুনরায় চেষ্টা করে, আর ব্যবসায়িক লজিকে শুধু একটি Handler লিখলেই হয়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.AntJob?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.AntJob) |
| **AI, ইন্টারফেস ও ভিশন** | | |
| [NewLife.AI](https://github.com/NewLifeX/NewLife.AI) | .NET-এর জন্য ওপেন-সোর্স AI ভিত্তি লাইব্রেরি: একীভূত IChatClient ইন্টারফেস দিয়ে 47টি মডেল সেবা প্রদানকারীকে যুক্ত করে এবং ফাংশন কলিং, MCP, মাল্টিমোডাল ও মাল্টি-এজেন্ট ক্ষমতা দেয়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.AI?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.AI) |
| [ChatAI](https://github.com/NewLifeX/NewLife.AI/tree/master/NewLife.ChatAI) | NewLife.AI-ভিত্তিক ওপেন-সোর্স স্ট্যান্ডার্ড Web চ্যাট সিস্টেম ও AI গেটওয়ে: মাল্টি-মডেল কথোপকথন, স্কিল ও ব্যবহার ব্যবস্থাপনা দেয়; স্বাধীনভাবে ডিপ্লয় করা যায় বা ASP.NET Core-এ এমবেড করা যায়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.ChatAI?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.ChatAI) |
| [NewLife.Imaging](https://github.com/NewLifeX/NewLife.Imaging) | সম্পূর্ণ ম্যানেজড .NET ইমেজিং ভিত্তি লাইব্রেরি: সিস্টেমের গ্রাফিক্স উপাদান ছাড়াই বহু ফরম্যাটের কোডেক, পিক্সেল প্রসেসিং ও 2D রেন্ডারিং করতে পারে এবং NativeAOT সমর্থন করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Imaging?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Imaging) |
| [NewLife.UI](https://github.com/NewLifeX/NewLife.UI) | শিল্প নিয়ন্ত্রণ HMI, মনিটরিং ড্যাশবোর্ড ও দেশীয় প্রযুক্তিনির্ভর অফিস অ্যাপ্লিকেশনের জন্য ক্রস-প্ল্যাটফর্ম UI ফ্রেমওয়ার্ক: সম্পূর্ণ ম্যানেজডভাবে UI ট্রি, লেআউট, স্টাইল ও ইনপুট রাউটিং দেয়; নেটিভ ব্রিজিংকে অগ্রাধিকার দেয় এবং প্রয়োজনে নিজস্ব অঙ্কনে ফিরে যায়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.UI?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.UI) |
| [NewLife.Vision](https://github.com/NewLifeX/NewLife.Vision) | .NET-এর জন্য ভিজ্যুয়াল বোঝাপড়ার লাইব্রেরি: পিক্সেলকে খোঁজা যায় ও সিদ্ধান্ত নেওয়া যায় এমন টেক্সট, বারকোড, অবজেক্ট ও মুখের ফলাফলে রূপান্তর করে; রিকগনিশন ইঞ্জিন বদলানো যায়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Vision?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Vision) |
| [NewLife.ML](https://github.com/NewLifeX/NewLife.ML) | .NET-এর জন্য টেবিল ও স্ট্রিম ডেটার মেশিন লার্নিং লাইব্রেরি: ডেটা আনা, প্রশিক্ষণ, সংরক্ষণ ও পূর্বানুমান—এই চার ধাপে ব্যবসায়িক টেবিলকে ডিপ্লয়যোগ্য মডেলে রূপান্তর করে এবং ONNX-এর মাধ্যমে বাইরে প্রশিক্ষিত মডেল পুনর্ব্যবহার করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.ML?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.ML) |
| **শিল্প ও IoT** | | |
| [NewLife.IoT](https://github.com/NewLifeX/NewLife.IoT) | ইন্টারনেট অব থিংসের স্ট্যান্ডার্ড লাইব্রেরি: একীভূত ড্রাইভার ইন্টারফেস, থিং মডেল ও ট্রান্সমিশন চুক্তি সংজ্ঞায়িত করে, IoT প্ল্যাটফর্ম ও হার্ডওয়্যার ড্রাইভারকে আলাদা রাখে এবং সিরিয়াল, TCP, HTTP-সহ সাধারণ ড্রাইভার দেয়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.IoT?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.IoT) |
| [NewLife.Modbus](https://github.com/NewLifeX/NewLife.Modbus) | শিল্প মাঠের Modbus প্রোটোকল লাইব্রেরি: মাস্টার ও স্লেভ দুই দিকই আছে, 19টি ফাংশন কোড এবং TCP/UDP/RTU/ASCII ট্রান্সমিশন কভার করে, একটানা ঠিকানাগুলো একসাথে করে ব্যাচে ডেটা সংগ্রহ সমর্থন করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Modbus?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Modbus) |
| [NewLife.Siemens](https://github.com/NewLifeX/NewLife.Siemens) | সিমেন্স S7 প্রোটোকল লাইব্রেরি: সম্পূর্ণ ম্যানেজডভাবে S7-200 থেকে S7-1500-সহ বিভিন্ন সিরিজে সংযোগ, DB ও ইনপুট/আউটপুট এলাকা পড়া-লেখা সমর্থন করে; অন্তর্নির্মিত PLC সিমুলেটর আছে এবং এটি IoT স্ট্যান্ডার্ড ড্রাইভার হিসেবেও ব্যবহার করা যায়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Siemens?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Siemens) |
| [NewLife.Omron](https://github.com/NewLifeX/NewLife.Omron) | ওমরন PLC প্রোটোকল লাইব্রেরি: FINS/TCP, FINS/UDP ও HostLink-এর মাধ্যমে নেটওয়ার্ক ও সিরিয়াল মডেল কভার করে; তৃতীয় পক্ষের নির্ভরতা ছাড়াই মেমরি এলাকা পড়া-লেখা ও ডিভাইস পর্যবেক্ষণ করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Omron?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Omron) |
| [NewLife.Melsec](https://github.com/NewLifeX/NewLife.Melsec) | মিতসুবিশি PLC যোগাযোগ লাইব্রেরি: সিরিয়াল FxLinks এবং MC, SLMP ইথারনেট ফ্রেমের মাধ্যমে FX, Q, iQ-R-সহ বিভিন্ন সিরিজ কভার করে; সম্পূর্ণ ম্যানেজড এবং বাণিজ্যিক লাইসেন্সের লাইব্রেরির উপর নির্ভর করে না। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Melsec?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Melsec) |
| [NewLife.Schneider](https://github.com/NewLifeX/NewLife.Schneider) | শ্নাইডার PLC যোগাযোগ ড্রাইভার: Modbus TCP-ভিত্তিক %MW, %M, %I, %QW-সহ নেটিভ ঠিকানা বিশ্লেষণ করে; ট্যাগভিত্তিক পড়া-লেখা ও স্বয়ংক্রিয় টাইপ রূপান্তরের মাধ্যমে প্রোটোকলের জটিলতা আড়াল করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Schneider?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Schneider) |
| [NewLife.OPC](https://github.com/NewLifeX/NewLife.OPC) | OPC UA ও OPC DA প্রোটোকল ড্রাইভার: দুই ধরনের OPC সার্ভারকে একীভূত IoT পয়েন্ট পড়া-লেখার ইন্টারফেসে নিয়ে আসে, গুণমান কোড ও টাইমস্ট্যাম্পসহ ফলাফল ফেরত দেয় এবং প্রসেস কন্ট্রোল ও উৎপাদন শিল্পে ডেটা সংগ্রহের জন্য তৈরি। | [![OPC UA](https://img.shields.io/nuget/dt/NewLife.OpcUa?style=flat-square&logo=nuget&label=OPC%20UA)](https://www.nuget.org/packages/NewLife.OpcUa) [![OPC DA](https://img.shields.io/nuget/dt/NewLife.OpcDa?style=flat-square&logo=nuget&label=OPC%20DA)](https://www.nuget.org/packages/NewLife.OpcDa) |
| [NewLife.BACnet](https://github.com/NewLifeX/NewLife.BACnet) | BACnet/IP বিল্ডিং অটোমেশন প্রোটোকল স্ট্যাক: সম্পূর্ণ ম্যানেজডভাবে ডিভাইস আবিষ্কার, প্রপার্টি পড়া-লেখা, COV পরিবর্তন সাবস্ক্রিপশন ও অ্যালার্ম পরিচালনা করে; ক্লায়েন্ট ও সার্ভার দুটোই আছে এবং IoT প্ল্যাটফর্মের ড্রাইভার হিসেবে ব্যবহার করা যায়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.BACnet?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.BACnet) |
| [NewLife.LoRa](https://github.com/NewLifeX/NewLife.LoRa) | LoRaWAN নেটওয়ার্ক ও অ্যাপ্লিকেশন সার্ভারের পূর্ণ স্ট্যাক: খাঁটি C# বাস্তবায়ন, Semtech গেটওয়েতে সংযোগ, OTAA/ABP নেটওয়ার্ক জয়েনিং, Class A/C ডাউনলিংক শিডিউলিং ও ডেটা সংরক্ষণ সম্পন্ন করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.LoRa?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.LoRa) |
| [ZeroIoT](https://github.com/NewLifeX/ZeroIoT) | হালকা IoT প্ল্যাটফর্ম ও এজ গেটওয়ে: সাউথবাউন্ডে NewLife.IoT ড্রাইভার দিয়ে ডিভাইস ডেটা সংগ্রহ করে, নর্থবাউন্ডে HTTP/MQTT-এর মাধ্যমে রিপোর্ট ও নিয়ন্ত্রণ পাঠায়; কাস্টম প্ল্যাটফর্মের স্ক্যাফোল্ড হিসেবে ব্যবহার করা যায়। | — |
| **যানবাহন নেটওয়ার্কিং** | | |
| [NewLife.JT808](https://github.com/NewLifeX/NewLife.JT808) | JT/T 808 যানবাহন অবস্থান ও পর্যবেক্ষণের সম্পূর্ণ চেইন: 2011/2013/2019 তিন সংস্করণের প্রোটোকল ও 70+ মেসেজ বডি কভার করে, সাথে TCP গেটওয়ে, Web ব্যবস্থাপনা ও কনজিউমার সার্ভিস দেয়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT808?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT808) |
| [NewLife.JT809](https://github.com/NewLifeX/NewLife.JT809) | JT/T 809 মন্ত্রণালয় মানের প্ল্যাটফর্ম আন্তঃসংযোগ প্রোটোকল: ওপর-নিচ স্তরের পরিবহন তদারকি প্ল্যাটফর্মের জন্য ক্লায়েন্ট ও সার্ভার দেয়, লিংক এনক্রিপশন সমর্থন করে এবং 2011/2013/2019 তিন সংস্করণের ব্যবসায়িক মেসেজ কভার করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT809?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT809) |
| [NewLife.JT1078](https://github.com/NewLifeX/NewLife.JT1078) | JT/T 1078 গাড়ির ভিডিও প্রোটোকল: RTP বিশ্লেষণ করে FLV/fMP4-এ রিমাক্স করে, TCP/UDP সংযোগ, HTTP/WebSocket লাইভ সম্প্রচার ও রেকর্ডিং রিপ্লে দেয়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT1078?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT1078) |
| **ডোমেইন কম্পোনেন্ট** | | |
| [NewLife.Office](https://github.com/NewLifeX/NewLife.Office) | .NET-এর জন্য ওপেন-সোর্স অফিস ডকুমেন্ট লাইব্রেরি: কোনো বাহ্যিক নির্ভরতা ছাড়াই Excel, Word, PPT, PDF-সহ বিভিন্ন ফরম্যাট একীভূতভাবে পড়ে-লেখে, আর AI সম্পাদনার জন্য স্ট্রাকচার স্ন্যাপশট ও অ্যাঙ্কর প্যাচ দেয়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Office?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Office) |
| [NewLife.Audio](https://github.com/NewLifeX/NewLife.Audio) | .NET-এর জন্য ক্রস-প্ল্যাটফর্ম অডিও প্রসেসিং লাইব্রেরি: সম্পূর্ণ ম্যানেজড বাস্তবায়নকে অগ্রাধিকার দিয়ে কোডেক, DSP, ভয়েস প্রি-প্রসেসিং ও কন্টেইনার পড়া-লেখা করে; সিগন্যাল চেইন অবাধে সাজানো যায়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Audio?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Audio) |
| [NewLife.Video](https://github.com/NewLifeX/NewLife.Video) | .NET-এর জন্য IoT পর্যবেক্ষণ ও রিয়েল-টাইম স্ট্রিমিং ভিডিও লাইব্রেরি: ফ্রেম-স্তরের API দিয়ে কোডেক, কন্টেইনার ও স্ট্রিম পুশিং সাজায় এবং ONVIF, GB/T 28181-সহ ভিডিও দৃশ্যপট কভার করে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Video?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Video) |
| [NewLife.Map](https://github.com/NewLifeX/NewLife.Map) | একটি IMap ইন্টারফেস দিয়ে বাইডু, আমাপ, টেনসেন্ট ও তিয়ানদিতু-সহ ভৌগোলিক সেবা একীভূত করে; অন্তর্নির্মিত স্থানাঙ্ক রূপান্তর ও একাধিক কী-এর সার্কিট ব্রেকার আছে, তাই সেবা প্রদানকারী বদলাতে কোড বদলাতে হয় না। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Map?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Map) |
| [NewLife.IP](https://github.com/NewLifeX/NewLife.IP) | সার্ভার-কেন্দ্রিক IPv4 অবস্থান লাইব্রেরি: অফলাইনে ইন-মেমরি ম্যাপে বাইনারি সার্চ করে পুরো টেবিল লোড করা এড়ায়; চাইলে ক্যাশসহ অনলাইন উৎসও ব্যবহার করা যায়, আর ডেটা ফাইল স্বয়ংক্রিয়ভাবে হালনাগাদ হয়। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.IP?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.IP) |
| [NewLife.Holiday](https://github.com/NewLifeX/NewLife.Holiday) | উপস্থিতি, শিফট ও বিলিংয়ের জন্য অফলাইন চীনা ছুটির দিন লাইব্রেরি: বছরের পর বছর ছুটি ও সমন্বিত কর্মদিবসের সময়সূচি অন্তর্নির্মিত, ভবিষ্যতের বছরও হিসাব করা যায়, সাথে চীনা চন্দ্রপঞ্জি ও 24টি সৌরপদ দেওয়া আছে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Holiday?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Holiday) |
| **টুল ও পণ্য** | | |
| [CrazyCoder](https://github.com/NewLifeX/XCoder) | ডেভেলপার ও অপারেশন দলের জন্য ক্রস-প্ল্যাটফর্ম অফলাইন টুলবক্স: কোড জেনারেশন, নেটওয়ার্ক ও শিল্প ডিভাইস ডিবাগিং, এনক্রিপশন/ডিক্রিপশন, রেগুলার এক্সপ্রেশন ও টেক্সট প্রসেসিং-সহ নিত্যপ্রয়োজনীয় সুবিধা একসাথে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.XCoder?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.XCoder) |
| [NewLife.UnitTest](https://github.com/NewLifeX/NewLife.UnitTest) | xUnit টেস্টের কার্যকরী ক্রম নিয়ন্ত্রণের লাইব্রেরি: সোর্স কোডের ক্রম অনুযায়ী চালানো যায়, অথবা TestOrder অ্যাট্রিবিউট দিয়ে অগ্রাধিকার ঠিক করা যায়, ফলে নির্ভরতাসম্পন্ন টেস্টগুলো প্রত্যাশিত ক্রমে চলে। | [![NuGet](https://img.shields.io/nuget/dt/NewLife.UnitTest?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.UnitTest) |
| [XProxy](https://github.com/NewLifeX/XProxy) | প্রক্সি সার্ভার হোস্ট: একই প্রসেসে NAT পোর্ট ফরওয়ার্ডিং, HTTP ফরোয়ার্ড ও রিভার্স প্রক্সি চালায়, সিস্টেম সার্ভিস হিসেবে ইনস্টল করা যায়, কনফিগারেশনের হট রিলোড ও NativeAOT সমর্থন করে। | — |
| [GitCandy](https://github.com/NewLifeX/GitCandy) | শুরু করে সঙ্গে সঙ্গে ব্যবহারযোগ্য সেলফ-হোস্টেড Git প্ল্যাটফর্ম: পাবলিক ও প্রাইভেট রিপোজিটরি, আর টিম ও ব্যক্তিগত দুই স্তরের অনুমতি সমর্থন করে; কোড ব্রাউজিং, Blame পর্যালোচনা ও কার্যক্রমের অডিট অন্তর্নির্মিত। | — |
| [LuckyClover](https://github.com/NewLifeX/LuckyClover) | পুরোনো হোস্ট থেকেও চালু করা যায় এমন .NET রানটাইম ইনস্টলার: সিস্টেম অনুযায়ী LTS/STS সংস্করণ বেছে নিয়ে নীরবে ইনস্টল করে, পুরোনো Windows ও Linux কভার করে। | — |

> ব্যাজগুলো প্রতিটি প্রজেক্টের প্রধান NuGet প্যাকেজ দেখায়; OPC-এর ক্ষেত্রে UA ও DA দুটি প্যাকেজ পাশাপাশি দেখানো হয়েছে, অন্য থিম প্যাকেজ, এক্সটেনশন প্যাকেজ ও স্যাটেলাইট প্যাকেজ সংশ্লিষ্ট NuGet পৃষ্ঠায় দেখুন। তালিকায় নেই এমন অন্যান্য কম্পোনেন্ট (Office এক্সটেনশন, বিভিন্ন প্রোটোকল ড্রাইভার ও স্কিন ইত্যাদি) দেখুন [NewLifeX সংগঠন](https://github.com/NewLifeX) এবং [newlifex.com](https://newlifex.com)।

## নিউলাইফ ডেভেলপমেন্ট টিম

<img src="https://newlifex.com/logo.png" width="48" align="right" alt="NewLife" />

নিউলাইফ টিম (NewLife) 2002 সালে প্রতিষ্ঠিত। দুই দশকেরও বেশি সময় ধরে দলটি .NET, IoT ও AI প্রযুক্তি ইকোসিস্টেমে নিবেদিত; প্রায় একশত ওপেন-সোর্স প্রজেক্টের নেতৃত্ব দেয় (ইকোসিস্টেম ম্যাপে 48টি মূল প্রজেক্ট রয়েছে), আর দলটির মূলমন্ত্র “শেখার কোনো ছোট-বড় নেই, যিনি জানেন তিনিই গুরু”।

ওপেন-সোর্স প্রজেক্টগুলো বিদ্যুৎ, লজিস্টিকস ও কুরিয়ার, চিকিৎসা ও স্বাস্থ্যসেবা, অটোমোটিভ ইলেকট্রনিকস, শিল্প নিয়ন্ত্রণ, শিক্ষা, আন্তঃসীমান্ত ই-কমার্স, এন্টারপ্রাইজ ব্যবস্থাপনা, ইন্টারনেট, বিগ ডেটা ও দেশীয় প্রযুক্তি উদ্ভাবনসহ বিভিন্ন শিল্প খাত জুড়ে রয়েছে; দলটি এসব খাতে সফটওয়্যার ও হার্ডওয়্যার সমন্বিত সমাধান দেয়।

ওপেন-সোর্স কম্পোনেন্টগুলো NuGet-এ মোট <!--nuget-total:start-->6.97M<!--nuget-total:end--> বার ডাউনলোড হয়েছে (সমগ্র ইকোসিস্টেমের হিসাবে, 2026-12 পর্যন্ত)।

ওয়েবসাইট: https://newlifex.com · ওপেন-সোর্স সংগঠন: https://github.com/NewLifeX · NuGet: https://www.nuget.org/profiles/newlife

<details>
<summary>WeChat অফিসিয়াল অ্যাকাউন্ট: 智能大石头 (স্ক্যান করে ফলো করুন)</summary>

![智能大石头](https://newlifex.com/stone.jpg)

</details>

## লাইসেন্স

এই প্রকল্পটি [MIT](LICENSE) লাইসেন্সের অধীনে লাইসেন্সপ্রাপ্ত।
