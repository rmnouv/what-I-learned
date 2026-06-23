# What I Learned

This repo is my study notes. It is everything I learned in school plus the extra notebooks I built on my own to understand things deeper. I wrote it like I am writing a note to my future self, so when I forget something later I can come back here and remember it.

The notebooks go in order, from the basics like linear regression all the way to a full GenAI application. The path is classical machine learning, then deep learning, then vision, then language, then GenAI systems, and finally MLOps.

## How I organized it

Each notebook follows the same shape. First the intuition, then the math and theory, then the algorithm, then how to evaluate it, then code where I build the important piece from scratch, and finally a practical guide.

For the deep learning notebooks I use PyTorch. I only hand write the one new mechanic of each topic, then I use the real `nn` modules for the rest.

There is also an `html` folder. It has an HTML version of every notebook, so I can open them in a browser without Jupyter.

## Foundations, the basics everything else needs

| # | Notebook | What it covers |
|---|---|---|
| 0a | [EDA](00_a_eda.ipynb) | Exploratory data analysis. Distributions, correlations, and finding problems before modeling. |
| 0b | [Preprocessing](00_b_preprocessing.ipynb) | Cleaning, scaling, encoding, imputation, and feature engineering. |
| 0c | [ETL](00_c_etl.ipynb) | Extract, transform, load. Reading different sources and building data pipelines. |
| 0d | [Statistical Tests](00_d_statistical_tests.ipynb) | Hypothesis testing. t-tests, chi-square, ANOVA, p-values, effect sizes. |
| 0e | [Information Theory](00_e_information_theory.ipynb) | Entropy, cross-entropy, KL divergence, mutual information, ELBO, EM. |
| 0f | [Graph Theory](00_f_graph_theory.ipynb) | Graphs, traversal, centrality. The structures behind PGMs and Graph RAG. |
| 0g | [Optimization](00_g_optimization.ipynb) | Convex optimization. Gradient descent, Newton, L-BFGS, KKT, duality. |
| 0h | [Deep Learning Optimization](00_h_dl_optimization.ipynb) | DL optimizers. SGD, momentum, Adam, AdamW, init, schedules, BatchNorm. |

## Block 1, Supervised Learning and Classical Models

| # | Notebook | What it covers |
|---|---|---|
| 01 | [Linear Regression](01_linear_regression.ipynb) | Least squares, the foundation of regression. |
| 02 | [Logistic Regression](02_logistic_regression.ipynb) | Linear classification with the sigmoid. |
| 03 | [Support Vector Machine](03_support_vector_machine.ipynb) | Maximum margin classifiers and the kernel trick. |
| 04 | [Decision Tree](04_decision_tree.ipynb) | Recursive splitting and interpretable models. |
| 05 | [Random Forest](05_random_forest.ipynb) | Bagged trees with feature randomness. |
| 06 | [AdaBoost and Gradient Boosting](06_adaboost_gradient_boosting.ipynb) | Boosting weak learners one after another. |
| 07 | [XGBoost, LightGBM, CatBoost](07_xgboost_lightgbm_catboost.ipynb) | The modern gradient boosting libraries compared. |
| 08 | [k-Nearest Neighbors](08_k_nearest_neighbors.ipynb) | Instance based, non parametric prediction. |
| 09 | [Naive Bayes, LDA, QDA](09_naive_bayes_lda_qda.ipynb) | Probabilistic generative classifiers. |
| 10 | [Model Selection and Evaluation](10_model_selection_evaluation.ipynb) | Cross validation, metrics, and the bias variance trade off. |
| 11 | [Stacking and Advanced Ensembles](11_stacking_advanced_ensembles.ipynb) | Combining models with a meta learner. |
| 12 | [Time Series Forecasting](12_time_series_forecasting.ipynb) | Trend, seasonality, ARIMA, classic forecasting. |
| 13 | [Advanced Time Series](13_advanced_time_series.ipynb) | State space models and more advanced methods. |
| 14 | [Generalised Linear Models](14_generalised_linear_models.ipynb) | GLMs, the exponential family and link functions. |
| 15 | [Survival Analysis](15_survival_analysis.ipynb) | Time to event modeling. Kaplan Meier and Cox. |
| 16 | [Bayesian Regression](16_bayesian_regression.ipynb) | Priors, posteriors, and uncertainty in regression. |
| 17 | [Generalized Additive Models](17_gam.ipynb) | Smooth nonlinear terms with GAMs. |

## Block 2, Clustering (Unsupervised)

| # | Notebook | What it covers |
|---|---|---|
| 18 | [K-Means](18_kmeans.ipynb) | Centroid based clustering. |
| 19 | [Hierarchical Clustering](19_hierarchical_clustering.ipynb) | Agglomerative trees and dendrograms. |
| 20 | [DBSCAN](20_dbscan.ipynb) | Density based clustering of any shape. |
| 21 | [Gaussian Mixture Models](21_gmm.ipynb) | Soft clustering with EM. |

## Block 3, Bayesian Methods and Probabilistic Graphical Models

| # | Notebook | What it covers |
|---|---|---|
| 22 | [Bayesian Fundamentals](22_bayesian_fundamentals.ipynb) | Priors, likelihoods, posteriors, conjugacy. |
| 23 | [Hierarchical Models](23_hierarchical_models.ipynb) | Partial pooling and multi level Bayesian models. |
| 24 | [Probabilistic Graphical Models](24_pgm.ipynb) | Bayesian and Markov networks, and inference. |
| 25 | [Boltzmann Machine](25_boltzmann_machine.ipynb) | Energy based models and their learning rule. |
| 26 | [Hidden Markov Models](26_hmm.ipynb) | Sequential latent states, forward backward, Viterbi. |
| 27 | [Gaussian Processes](27_gaussian_processes.ipynb) | Non parametric Bayesian regression with kernels. |

## Block 4, Dimensionality Reduction

| # | Notebook | What it covers |
|---|---|---|
| 28 | [PCA, PPCA, Factor Analysis](28_pca_ppca_fa.ipynb) | Linear projections and latent variable views. |
| 29 | [ICA](29_ica.ipynb) | Independent component analysis and source separation. |
| 30 | [MDS, t-SNE, UMAP](30_mds_tsne_umap.ipynb) | Non linear manifold learning for visualization. |

## Block 5, Specialized ML

| # | Notebook | What it covers |
|---|---|---|
| 31 | [Anomaly Detection](31_anomaly_detection.ipynb) | Outlier and novelty detection methods. |
| 32 | [Matrix Factorization and Recommenders](32_matrix_factorization_recommender_systems.ipynb) | Collaborative filtering and latent factors. |
| 33 | [Nonparametric Stats and Density Estimation](33_nonparametric_statistics_density_estimation.ipynb) | KDE and distribution free methods. |

## Block 6, Deep Learning Architectures (PyTorch)

| # | Notebook | What it covers |
|---|---|---|
| 34 | [MLP and Forward Pass](34_mlp_forward_pass.ipynb) | The multilayer perceptron and forward propagation. |
| 35 | [Backpropagation and Computation Graphs](35_backpropagation_computation_graphs.ipynb) | Gradients with the chain rule and autodiff. |
| 36 | [Regularization and Generalization](36_regularization_generalization.ipynb) | Dropout, weight decay, and why nets generalize. |
| 37 | [Loss Functions for Deep Learning](37_loss_functions_deep_learning.ipynb) | Cross entropy, MSE, and task specific losses. |
| 38 | [Training Loops in PyTorch](38_training_loops_pytorch.ipynb) | The standard training and eval loop. |
| 39 | [Convolutional Neural Networks](39_convolutional_neural_networks.ipynb) | Convolutions, pooling, and spatial features. |
| 40 | [Recurrent Neural Networks](40_recurrent_neural_networks.ipynb) | RNN, LSTM, GRU for sequences. |
| 41 | [Attention and Transformers](41_attention_transformers.ipynb) | Scaled dot product attention and the Transformer. |
| 42 | [Autoencoders and VAE](42_autoencoders_vae.ipynb) | Representation learning and the reparameterization trick. |
| 43 | [Generative Adversarial Networks](43_generative_adversarial_networks.ipynb) | The generator and discriminator game. |
| 44 | [Diffusion Models](44_diffusion_models.ipynb) | Forward noising and the learned reverse denoiser (DDPM). |

## Block 7, Training and Learning Paradigms

| # | Notebook | What it covers |
|---|---|---|
| 45 | [Training at Scale](45_training_at_scale.ipynb) | Mixed precision, gradient accumulation and checkpointing, DDP and FSDP. |
| 46 | [Representation Learning](46_representation_learning.ipynb) | Metric learning (triplet and contrastive) and embedding evaluation. |
| 47 | [Self-Supervised Learning](47_self_supervised_learning.ipynb) | SimCLR and NT-Xent, BYOL and DINO, masked and causal modeling. |
| 48 | [Semi-Supervised Learning](48_semi_supervised_learning.ipynb) | Pseudo labeling and consistency (FixMatch). |
| 49 | [Learning Theory and Generalization](49_learning_theory_generalization.ipynb) | ERM, PAC, VC, Rademacher, double descent. |
| 50 | [Adaptive Learning](50_adaptive_learning.ipynb) | Active, online, continual, curriculum learning, weak supervision. |
| 51 | [Transfer, Robustness and Uncertainty](51_transfer_robustness_uncertainty.ipynb) | Meta learning, domain shift, OOD, calibration. |

## Block 8, Computer Vision

| # | Notebook | What it covers |
|---|---|---|
| 52 | [Transfer Learning and Fine-Tuning](52_transfer_learning_finetuning_vision.ipynb) | Feature extract versus fine tune on pretrained backbones. |
| 53 | [Object Detection](53_object_detection.ipynb) | IoU, NMS, mAP, and the detection pipeline. |
| 54 | [Image Segmentation](54_image_segmentation.ipynb) | U-Net, Dice loss, mIoU. |
| 55 | [Vision Transformers](55_vision_transformers.ipynb) | Patch embeddings and the ViT. |
| 56 | [Multimodal and Vision-Language](56_multimodal_vision_language.ipynb) | CLIP style dual encoders and zero shot classification. |

## Block 9, NLP and Large Language Models

| # | Notebook | What it covers |
|---|---|---|
| 57 | [Tokenization and Text Preprocessing](57_tokenization_text_preprocessing.ipynb) | Byte Pair Encoding from scratch. |
| 58 | [Word Embeddings and Neural LMs](58_word_embeddings_neural_lm.ipynb) | Skip gram with negative sampling. |
| 59 | [LLM Fundamentals](59_llm_fundamentals.ipynb) | Decoder only models, scaling laws, decoding strategies. |
| 60 | [Fine-Tuning and PEFT](60_finetuning_peft.ipynb) | LoRA and instruction tuning. |
| 61 | [RL for Alignment](61_rl_for_alignment.ipynb) | RLHF, PPO, DPO. |
| 62 | [LLM Evaluation and Benchmarking](62_llm_evaluation_benchmarking.ipynb) | EM and F1, LLM as judge, Elo ranking. |

## Block 10, GenAI Systems

| # | Notebook | What it covers |
|---|---|---|
| 63 | [Embeddings and Vector Search](63_embeddings_vector_search.ipynb) | Exact kNN, IVF approximate search, recall at k. |
| 64 | [RAG](64_rag.ipynb) | Retrieval augmented generation. Chunk, embed, retrieve, ground, abstain. |
| 65 | [Prompting and Reasoning](65_prompting_reasoning.ipynb) | Chain of Thought, self consistency, Tree of Thoughts, ReAct. |
| 66 | [Graph RAG and Knowledge Graphs](66_graph_rag_knowledge_graphs.ipynb) | Triples, traversal, multi hop questions, communities. |
| 67 | [Agents, Tool Use and Function Calling](67_agents_tool_use_function_calling.ipynb) | Tool schemas, validating dispatch, the agent loop. |
| 68 | [Model Context Protocol (MCP)](68_model_context_protocol.ipynb) | The JSON-RPC tool and resource standard, like USB-C for AI tools. |

## Block 11, Production and MLOps

| # | Notebook | What it covers |
|---|---|---|
| 69 | [Model Serving and Optimization](69_model_serving_optimization.ipynb) | FastAPI, ONNX, quantization, pruning, distillation. |
| 70 | [LLMOps and Observability](70_llmops_observability.ipynb) | Tracing, cost accounting, caching, guardrails, eval harnesses. |
| 71 | [Monitoring, Drift and CI/CD](71_monitoring_drift_cicd.ipynb) | PSI and KS drift, Page-Hinkley, eval gates, canary deploys. |

## Block 12, Capstone and Next Steps

| # | Notebook | What it covers |
|---|---|---|
| 72 | [Capstone, End-to-End GenAI App](72_capstone_genai_application.ipynb) | A full knowledge assistant that ties retrieval, agents, guardrails, eval, serving and monitoring together. |
| 73 | [Practice Projects Index](73_practice_projects_index.ipynb) | A roadmap of projects to build next, grouped by block. |

These are my notes, written so I can remember. From linear regression all the way to a monitored and served GenAI application. This is the path I am taking from studying data science to building real AI and ML systems.
