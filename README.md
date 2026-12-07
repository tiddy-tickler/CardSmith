# CardSmith

**Turn your physical card collection into a digital collection without doing everything by hand.**

I'm building CardSmith because organizing a large collection of trading cards shouldn't mean spending days photographing, cropping, looking up and typing in information for every single card.

The idea is pretty simple. Take pictures of your cards, even entire binder pages, and let the software do as much of the work as possible. You should be able to go through the results, fix anything it got wrong and get on with your day.

CardSmith is in active development, with an initial Windows beta now the immediate priority. I'm testing it on real collections and getting it ready for people outside the development environment to try. This is the public project page; the application source remains private.

**Project update — December 7, 2026:** I'm working toward an initial public Windows beta, targeting December 11, 2026. That's a development target, not a guaranteed release date. There is no public application download yet. I'll announce the download here once the build is ready for distribution.

## What I'm building it to do

| Feature | What it means for you |
| --- | --- |
| Bulk import | Add pictures, scans or entire binder pages, with backs if you have them. |
| Automatic cropping | Find individual cards, straighten them and get them ready to read. |
| Front/back pairing | Keep both sides of the same card together without guessing when a match is unclear. |
| Local OCR | Read visible names, years, card numbers, manufacturers and other details. |
| Identification | Look up possible matches using permitted reference data and flag anything it can't confidently identify. |
| Inventory | Keep your collection, images, search, corrections and source information in one place. |
| Optional appraisal | Look up values when you ask for them, using the identity and available market evidence. |
| Reporting | Export your collection and appraisal information. |

The goal is to get the clear, straightforward cards through automatically and leave you with the ones that actually need attention. Your original pictures and confirmed corrections should stay intact.

## Why local-first?

I don't want people to need an internet connection, an AI subscription, an API key or a paid service just to scan and organize the cards they already own.

The plan is to handle the core work locally using image processing, OCR and smaller, purpose-built models where they actually help. General-purpose generative AI isn't supposed to be a requirement.

Online research and valuation are separate and optional. Importing a card shouldn't automatically send it to an online service. If you want values, you can ask for them after reviewing the cards.

## What cards will it support?

Baseball cards are my current real-world testing focus, but CardSmith isn't designed around baseball alone. Finding the physical edges of a card and reading the text on it should work independently of its brand, layout or category. Matching that information to an exact card printing depends on the available reference data.

Other sports cards, Pokémon, Yu-Gi-Oh! and Magic: The Gathering are part of the wider goal. Full recognition and appraisal coverage for those categories has not been established.

## Where things stand

The current development version already has working components for local image import, OCR, inventory, crop review, pairing and exports. Work is progressing in parallel on physical card detection, reading and identification, inventory, optional appraisal, and customer installation.

Here are some actual development results, rather than promises about what a future download will do:

- An earlier offline test processed 23 real source images into 135 processing records without recorded source or record failures. None had a confirmed exact ID or numeric valuation; they still needed review.
- A more recent individual-card test processed four existing real card crops into four inventory records with saved OCR observations. Reopening and rescanning retained all four record IDs and crop images, reused the cached OCR, and exported all four records. Two identities were provisional and two unresolved; none was independently confirmed. This demonstrates part of the downstream workflow, not automatic cropping accuracy.
- An experimental physical-card detector improved the number of high-overlap proposals on one reviewed binder page. It is still being evaluated; its suggestions are not proof that automatic cropping is reliable across collections.
- Recent development changes improve crop review, card-number reading, inventory preservation, appraisal evidence handling and normal-user Windows startup. These changes are not yet included in a new downloadable tester build.

The biggest priorities are reliable cropping and reading on real collection photos, reducing unnecessary manual work, and finishing a usable customer build. The beta will disclose unsupported formats, uncertain results and other limitations rather than pretend everything works.

## Real CardSmith output

Here are 32 actual crop outputs from the software. Some are good, some need work, and that's the point. I want people to see what it's actually doing rather than just show off the best results.

All 32 examples are shown right here. These aren't verified card IDs, confirmed front/back pairs or an accuracy benchmark.

<table>
<tr>
  <td align="center"><img src="./CardSmith-Public-Gallery/08ff2a617757327a7f5992b3dc4039b47471686e20a138c0cc2827cec61ee438.jpg" alt="Representative image 1" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/1406f57608a049e84051849f9e05eba7d6e0982dbad02cb854d9830a11ac42a1.jpg" alt="Representative image 2" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/2117f3a2be111fb62949a79fa9ed57196a60fce5de615773c48dc9b59e4175f5.jpg" alt="Representative image 3" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/246865722448aad196f9cae081e2fe5604dc466f0c9074edb5f41e9bfe42c239.jpg" alt="Representative image 4" width="180"></td>
</tr>
<tr>
  <td align="center"><img src="./CardSmith-Public-Gallery/2669fcda8830e87fa4ca97a7052a049545e226017c18999a694838807a2468d3.jpg" alt="Representative image 5" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/332332f6de819bca13ca271a4bdc4090229072be5370b6021c77c9b8134fb693.jpg" alt="Representative image 6" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/3e4189482dadf99f9e95c761e950a60c14e7d890fe7d3deefb8b03a4c70a008c.jpg" alt="Representative image 7" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/42e70e2949f51e0e171557a4cb2e13c5d066fd66a0477b01b5c04132481a63af.jpg" alt="Representative image 8" width="180"></td>
</tr>
<tr>
  <td align="center"><img src="./CardSmith-Public-Gallery/4967440f15186c059ca35fbd67cc83c90afe82f15026ed5bc35df412121596e4.jpg" alt="Representative image 9" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/4a6c5dd732fcc820f729453abf4d015782dbf70e443e3112ce9f5889b265b11d.jpg" alt="Representative image 10" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/4b6ab444a25487acc5153ea90014be90bea52e1aaaa777ad7746179e76fce0a0.jpg" alt="Representative image 11" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/64a242cefa9f5efe33bd87171f0a97fed0d5e2d74394d1ebd5759a5072514f2e.jpg" alt="Representative image 12" width="180"></td>
</tr>
<tr>
  <td align="center"><img src="./CardSmith-Public-Gallery/6bfa61b1159fb2469beade65bc744c95f40be9d6b4971965e9c7522815e65e2d.jpg" alt="Representative image 13" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/88c25c7796c83bd82c5f7c2d203604e84d670632297ce59c0153fcec77ff5f36.jpg" alt="Representative image 14" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/88e2eb4f0df50d27611bfaadf731f8127841b4094b05d1efff06b93114d37326.jpg" alt="Representative image 15" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/8e5504f812a185a08ee779a6ec255135889dcaab895792dcb8b0a776d749d913.jpg" alt="Representative image 16" width="180"></td>
</tr>
<tr>
  <td align="center"><img src="./CardSmith-Public-Gallery/9c55bd255782e94885a36763e179b623116e7308993a4029f56036648a48789f.jpg" alt="Representative image 17" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/beabdcf7f275a953a010a34ad7167a1cf9d4fe3afbba811029e89d3e93903e5e.jpg" alt="Representative image 18" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/c1b820e59a1dc00cad5c61e8fb8df61f68192fd60c742aa294ec27520ca1d48c.jpg" alt="Representative image 19" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/ca3b697e6211a09da9ca42a2b955cfebc8286819b36dc25e2007f52abb1c7bba.jpg" alt="Representative image 20" width="180"></td>
</tr>
<tr>
  <td align="center"><img src="./CardSmith-Public-Gallery/cb8cfab0ae05230bd2b807698d85668cddc573edbbad21ebfd8ae3982d1def80.jpg" alt="Representative image 21" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/d7ca87497c9b26cc4428092305a315876dbafff71bb69c51f86082415daef94d.jpg" alt="Representative image 22" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/d7fff56ecd1068d11171ae7c8c896793603739ff190fc4f07b815d5c9d288606.jpg" alt="Representative image 23" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/d930593e6c055501dcc96cda0aa934064e904259c843f1cef9340d08edef3e41.jpg" alt="Representative image 24" width="180"></td>
</tr>
<tr>
  <td align="center"><img src="./CardSmith-Public-Gallery/e4b640313d168ea55301922061de51f6d619c816c1d40d5e2ec03fa32bcddba7.jpg" alt="Representative image 25" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/e85748a0f409f5fce87f20a648ddbbef81a2d56f3a2caa5ddf9f42944c8ba0f0.jpg" alt="Representative image 26" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/e963b28f45e19a88be91be1c14599a6194f57f932019f9e65f5ddf1fa5bcea0d.jpg" alt="Representative image 27" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/ea1fa9a30df8959509707940d1a1d92eb86b538f3d1a8ef59297b78a9c5e8b79.jpg" alt="Representative image 28" width="180"></td>
</tr>
<tr>
  <td align="center"><img src="./CardSmith-Public-Gallery/eb41d8e60779111b38f6d6fa501c105d6badfc2bc39faec171b377fbfe7d90f1.jpg" alt="Representative image 29" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/f09c67f06dafb48c872ee7f3d81a909223063376a172f1a1682c6450b7f56409.jpg" alt="Representative image 30" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/f98bd2668407e7d5381712071e8bfff01a0bbcf6e1dded4252241d039bb4dbc3.jpg" alt="Representative image 31" width="180"></td>
  <td align="center"><img src="./CardSmith-Public-Gallery/fff0822f5a6efcb08c377b63d6941aa120c72957bb4eae2d14a9e1a5d8df2066.jpg" alt="Representative image 32" width="180"></td>
</tr>
</table>

**Want to see more?** I've put together a separate gallery with more of CardSmith's actual results, including examples that still need work. You can browse the pictures directly on GitHub without downloading anything.

These images come from various stages of CardSmith's development, including some of the earliest attempts at automatic card detection and cropping. The software has already progressed beyond many of the issues shown here.

I've intentionally included the good, the bad and the downright ridiculous results, along with some of the original source images. I want people to see the actual development process, not just a collection of handpicked successes.

These pictures show where CardSmith has been, not necessarily where it is today.

**[View the extended image collection](https://github.com/tiddy-tickler/CardSmith/releases/tag/image-gallery-2026-11-16)**

## What I'm working toward

| Priority | Goal |
| --- | --- |
| 1 | Better card detection, cropping and orientation on real photos. |
| 2 | More accurate front/back pairing, OCR and exact card identification. |
| 3 | Faster processing with less manual work on large collections. |
| 4 | Better inventory editing, recovery, exports and installation. |
| 5 | Finish and distribute the initial Windows beta, then expand hardware and platform testing. |
| 6 | Support more card categories and permitted reference and pricing services. |

My long-term speed target is around 10,000 cards in eight hours on suitable hardware. I'm measuring crop and identification outcomes card by card, rather than letting a good average hide failed cards. The physical crop target is at least 90% overlap per card. The longer-term identification goals remain at least 95% independently verified correctness among automatically confirmed exact printings and at least 90% automatic coverage. These are development goals, not achieved performance claims. I haven't qualified those targets on independent representative tests yet. The initial beta is about practical usefulness, with uncertain results clearly marked for review.

I'd rather have the app leave a price blank than make up a number. Zero incorrect numeric valuations is the goal.

## Get involved

If you collect, buy or sell cards, I'd like to hear what would actually make this useful for you. Suggestions, feedback and interest in testing are welcome.

- [Leave feedback or suggest a feature](https://github.com/tiddy-tickler/CardSmith/issues/new)
- [Follow the project](https://github.com/tiddy-tickler/CardSmith)

Please keep private collection information, credentials, unredacted logs and copyrighted datasets out of public issues. Private test builds are shared separately with approved testers. The initial public beta download will be announced here when it passes the necessary release checks; the December 11 target is not a guarantee.

## Supporting the project

I'm developing CardSmith independently. If you like the idea and want to help, sharing it, giving feedback or offering technical help all count. Financial support is entirely optional.

**[Support CardSmith on GoFundMe](https://gofund.me/729fbb185)**

## A quick note

I'm keeping the application source, internal development material and private test data separate from this showcase. This page doesn't grant a software license or permission to distribute the application.

CardSmith is meant to help identify and appraise cards, not replace professional grading or guarantee what a card will sell for. It's an independent project and isn't affiliated with or endorsed by the card brands or publishers mentioned here.
