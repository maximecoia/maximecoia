<div align="center">

# Maxime Coia

**Linux, networks and C, on the way to running models in production.**

<img src="https://skillicons.dev/icons?i=linux,docker,kubernetes,prometheus,bash,c,py,pytorch,git,githubactions" alt="Linux, Docker, Kubernetes, Prometheus, Bash, C, Python, PyTorch, Git and GitHub Actions">

</div>

I am a student at 42 Marseille, and a former bank advisor. I am heading to
infrastructure for machine learning, where the question is no longer whether a
model is correct but what it costs to run and what happens when it breaks.

**Looking for an SRE or infrastructure internship**, once the 42 common core
is complete. I estimate that between May and July 2027.

## Start here

| Project | What it shows |
|---|---|
| **[A model server on Kubernetes, broken on purpose](https://github.com/maximecoia/learning_tree-ML-systems/tree/main/ms-04-infrastructure/ops-01-operations)** | llama-server read by Prometheus, with its only pod deleted under load. Clients lost 8 requests in 6 seconds, then 1 and 3 with two replicas. Alert, post-mortem and raw data included. |
| **[Born2beroot](https://github.com/maximecoia/learning_tree-ML-systems/tree/main/ms-02-python-sysadmin/sh-01-b2br)** | A Debian server installed by hand: LUKS and LVM partitions, SSH without root login, a firewall with one open port, sudo logging, and a Bash monitoring script run by cron. |
| **[unix-toolbox](https://github.com/maximecoia/unix-toolbox)** | `echo`, `cat`, `cp` and `wc` rebuilt in C on system calls. CI cuts writes to one byte and makes reads fail with `EIO`. Out of 14 bugs added on purpose, the tests [catch 13](https://github.com/maximecoia/unix-toolbox#what-the-tests-prove). |
| **[A GPT trained on Jules Verne](https://github.com/maximecoia/learning_tree-ML-systems/tree/main/ms-00-foundations/l1-01-gpt-corpus)** | 164,065 parameters, attention written by hand, 69 seconds of training on a laptop CPU. Dev loss 1.7480, against 2.3928 for a counted bigram. Data, configuration and weights are published, so you can replay it. |

## The rest of the work

**[learning_tree-ML-systems](https://github.com/maximecoia/learning_tree-ML-systems)**
is the public record of my roadmap, kept as the work happens.

* **[42 common core](https://github.com/maximecoia/learning_tree-ML-systems#the-42-common-core).**
  libft, ft_printf, get_next_line, push_swap, Born2beroot and NetPractice,
  validated by the school, and the first eight modules of the Python piscine.
* **[Measured inference](https://github.com/maximecoia/learning_tree-ML-systems/blob/main/ms-03-inference-basics/README.md).**
  40 exercises: timing without being fooled by warm-up, prefill and decode, the
  KV cache, quantization, and the point where a served model breaks under load.
* **[Decisions](https://github.com/maximecoia/learning_tree-ML-systems/blob/main/DECISIONS.md).**
  What changed in the roadmap, and the evidence behind each change.

## Now

At 42, the Python piscine. On the roadmap, a test suite and a CI for push_swap,
then Helm and Terraform for the Kubernetes server. [Live progress](https://github.com/maximecoia/learning_tree-ML-systems#where-the-work-stands)

## Contact

[Email](mailto:coiamaxime@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/maxime-coia/) ·
[Site](https://portfolio-mu-peach-72.vercel.app) ·
[X](https://x.com/MaximeCoia)
