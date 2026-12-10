# 20261203

[🐍🧑‍💻 ⚡️Lightning Talks](https://www.meetup.com/canberra-python-meetup-group/events/316678620)

This month of December, we'll be closing off the year with a selection of great lightning talks!

At 5 minutes each, we'll likely finish early with time to head to the nearby pub!

# 20261105

[🐍 Git Blame: AI Edition - Jonah Sullivan](https://www.meetup.com/canberra-python-meetup-group/events/316413550)

When an AI-generated code snippet turns out to have a past, who gets the blame? This talk takes a practical look at AI-assisted coding, open-source licenses, copyright, and provenance. We'll separate hype from reality, examine the risks that matter, and discuss how developers can confidently use AI tools while keeping their projects audit-friendly and contract-safe.

Jonah Sullivan is an Experienced Geospatial Professional with a strong background in environmental science, geospatial data engineering, and international partnership leadership. Proven track record managing significant technical programs, building data pipelines and open-source Python tooling, and contributing to global geospatial standards initiatives, with particular expertise in data quality and governance, including governance maturity assessments, cross-agency data stewardship, and automation.

# 20261001

[🐍 How to build a conversational voice AI assistant, and why you'd want to](https://www.meetup.com/canberra-python-meetup-group/events/315983530)

We learn to talk before we can read, write, or type, making voice humanity's most natural form of communication. Yet for decades, we have forced ourselves to interact with machines through rigid code and text queries. Today, technology is finally catching up. By combining speech-to-text, large language models, and text-to-speech, we can now build seamless conversational interfaces that solve real-world problems. To prove it, I built an AI voice assistant to help me navigate the incredibly complex rules, mechanics, and card interactions of Magic: The Gathering. Plus, I'll walk you through a bunch of other use cases, and how you can apply this to your applications.

Mish is a multi-talented personality in the tech and gaming communities. Mish has worked in the technology space for the last decade and has a tonne of experience in developer advocacy, community management, marketing, and content creation. Mish has spoken at over 400 events on topics like AI, the future of work, communication, teamwork, and has given technical demos. She's a respected leader in the hackathon community, having won, organised, and mentored over 120 hackathons.
Mish is a successful entrepreneur and founder, having co-founded several companies – including an artificial intelligence company, and as a result, sits at the forefront of Melbourne’s science, tech, esports, and startup scenes. In her 'spare' time she’s a streamer, journalist, loves playing sports, and is always working on something exciting.

# 20260903

[🐍 From Meetup to YouTube: The why and how of talk recording](https://www.meetup.com/canberra-python-meetup-group/events/314223745)

You're at a Canberra Python Meetup:
    As the audience - you want to recap on what was said, and await the recording.
    As the speaker - you nailed your talk, and want to share it to the world.
    As a future attendee - you want to know what you're getting yourself into.
In this talk, you'll go behind the scenes on what it takes to record a meetup talk.
You'll get an understanding of what's needed on the day, as well as the ups and downs of the engineering behind the editing process before uploading.
By the end of this talk, you'll have:
    Learned why recording is important
    Learned the engineering behind what it takes
    And optionally, be inspired to do your own meetup recording!

Evan is a serial international speaker and engineering productivity advocate who values frictionless simplicity, taming tech debt, thinking in systems, and tightening feedback loops - all to improve the developer experience and achieve nohumanerrors.com
When he's not working on his next talk or project idea, you may catch him as an organiser for PyCon Australia and Snow Gum Summit - Australia's 1st (and only) tech conference on snow.

# 20260806

[🐍 Orchestration and Embracing Analytic Turtles](https://www.meetup.com/canberra-python-meetup-group/events/314223744)

What happens when 150 expert teams tackle the same question and same data? How to orchestrate small and large-scale analytic projects in Python?
A common assumption is that analytic workflow is a straight path from data to visualisation when the domain question is well scoped. In this talk, Charles will share insights from a project which challenges that assumption. In addition, we'll pop the analytic hood to deep dive orchestration implentation using Dagstar python assets to manage SQL, R, Python, and shell scripts in symphony.
Over 150 ecological research teams were provided with two well-scoped questions and accompanying smallish datasets of ecological field data with good coverage. Charles is applying various exploratory data analysis techniques to examine the different choices these research teams made. Her collaborator, Melbourne-based metascientist, Hannah Fraser designed the original experiment and keeps Charles tethered to the ecological context.
People speak of modelling choices as ‘forking paths’, but this analogy is too clean to describe the multitude of alternate choices uncovered. Instead, the more you look, the more you see: essentially it’s turtles all the way down. In this presentation, Charles will show the layers of analytic ‘turtles’ she has uncovered, beginning with the choice of source column in which there is surprisingly little consensus!
Come for pizza, and stay for a lively discussion about the many turtle facets of analytical choice.

Dr Charles T. Gray is a datapunk (variously applied mathematician, data scientist, data architect, analytics engineer, research software engineer) and reformed pianist. She has wrangled analytic questions in scientific research, video games, neuromarketing, and telecommunications across the last 15 years in Europe and Australia.

# 20260702

[🐍 Python HPC in 2026 with Mojo and CuPy](https://www.meetup.com/canberra-python-meetup-group/events/314223743)

Numpy is the usual first choice for High Performance Computing in
Python, but numpy is based on FORTRAN and C code from the previous
century. Mojo is a new language for HPC and AI programming that works
well with Python, and there have been some significant changes since
the CPUG talk I gave in February 2025. CuPy gives Python programmers
access to the widely used CUDA libraries for GPU computing. This talk
will give a short introduction and overview of Mojo and CuPy, and why
you might decide to use them.

Hugh is a frequent CPUG attendee and definitely knows what he's talking about.

# 20260604

[🐍 When Document Conversion Fails Quietly, Everything Downstream Pays the Price](https://www.meetup.com/canberra-python-meetup-group/events/313751627)

Most AI and data pipelines treat document conversion as a solved problem.
It isn’t.
PDFs lose captions. Tables flatten. Numbered lists reset. Reading order breaks. The converter returns “success” and the pipeline moves on — even when the meaning has already been damaged.
The file is intact.
The meaning is gone.
This talk explores why document conversion is not just a file format problem, but a meaning preservation problem — and why these failures often go unnoticed until much later, in contexts where the original document is no longer easy to verify.
I’ll introduce **any-doc-to-md**, an open-source approach that treats conversion as a competitive and observable process: run multiple converters, compare outputs, score structural quality, and audit the result.
The goal is not another converter. The goal is to make document conversion measurable, testable, and auditable.
This session is aimed at engineers working with document pipelines, RAG systems, knowledge bases, or any workflow where correctness matters.
If your pipeline trusts “successful conversion” without evidence, this talk is for you.

Dr Timur Yusupov is a Principal Architect/Engineer based in Sydney, with 15+ years of experience building data and AI systems in regulated and high-stakes environments. His work focuses on making real-world pipelines more reliable, auditable, and resilient — particularly where document processing, retrieval, and data quality directly impact decisions. He develops open-source tools such as TRACE and any-doc-to-md to surface and address failure modes that often go unnoticed until they become operationally or commercially costly.

# 20260507

[🐍 Training models from scratch in Pytorch](https://www.meetup.com/canberra-python-meetup-group/events/313751621)

How exactly are machine learning models trained, and how do they work? While there's a lot of excitement around recent advances in AI, fewer are familiar with the underlying tools for building models. In recent years, the ML ecosystem has converged around Pytorch due to its powerful abstractions and ecosystem. In this talk, we'll be peering into the black box of neural networks by training a simple language model in real-time from scratch.

Harry Wu is a final-year mathematics and computer science student at ANU and has been an academic tutor for 4 courses, including Introduction to Machine Learning. He's worked in various positions at a trading firm, the Australian Government, and in tech, but is most interested in AI Safety and mitigating the risks of advanced AI systems to humankind.

# 20260409

[🐍 Writing Python for FPGAs](https://www.meetup.com/canberra-python-meetup-group/events/313751617)

A tour through the Amaranth hardware definition language (HDL) and the open source fpga compilers, and what Python can look like when parallelism is native to the platform
