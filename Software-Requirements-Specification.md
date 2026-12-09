
## AIdubLer SRS
---

## Content

1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [System Features](#3-system-features)
4. [External Interface Requirements](#4-external-interface-requirements)
5. [Nonfunctional Requirements](#5-nonfunctional-requirements)
6. [Other Requirements](#6-other-requirements)
- [Appendix A: Glossary](#appendix-a-glossary)
- [Appendix B: Analysis Models](#appendix-b-analysis-models)
- [Appendix C: Issues List](#appendix-c-issues-list)

---

## 1. Introduction

### 1.1 Purpose

This document specifies the requirements for an AI study assistant that helps a learner master material the learner provides. The system reads documents uploaded by the learner (PDF, DOCX, PPTX), answers the learner's questions using only that material, generates single-choice tests to verify the learner's knowledge, and records the learner's progress locally.

The tool is universal: it is not tied to any subject area, and it makes no assumptions about the learner's field of study.

Conversational tutoring, in which the system conducts an adaptive dialogue, paces explanations over several sessions and reacts to the learner's demonstrated weaknesses, is a planned future extension. It is recorded in this document for roadmap traceability only and is outside the scope of version 1.

The immediate motivation of the project is to test whether a minimal, local-first, retrieval-grounded assistant is useful for studying user-supplied material at all.

### 1.2 Document Conventions

The word "shall" marks a mandatory requirement; "should" marks a recommendation. Requirement identifiers are used throughout:

- **FR** — functional requirement
- **NFR** — non-functional requirement
- **F** — system feature
- **I** — open issue

Priorities are **High**, **Medium** and **Low**.

Domain terms used in requirements:

| Term | Definition |
|------|------------|
| **Material** | A document uploaded by the learner. |
| **Project folder** | A container created by the learner that groups one or more materials and scopes all question answering and testing. |
| **Chunk** | A text fragment produced by splitting a material; the unit of retrieval. |
| **Embedding** | The local vector representation of a chunk. |
| **Top-k** | The number of chunks retrieved for a single model request. |
| **Grounded answer** | An answer derived exclusively from retrieved chunks of the selected project folder. |
| **Attempt** | One completed run of a test. |
| **Knowledge level** | The derived indicator displayed to the learner after an attempt. |

### 1.3 Intended Audience and Reading Suggestions

The product is open software aimed at the general public. Its primary users are students and independent learners who already possess study material and want to check and consolidate their understanding of it.

The document is also intended for:

- **Developers and contributors** who implement or extend the project.
- **Testers** who derive test cases from requirements.
- **Maintainers** who review the project's scope and roadmap.

Readers new to the project should read Sections 1 and 2, then Section 3 for behaviour and Section 5 for quality targets. Section 4 is required reading for implementers. Appendices A–C support terminology, design context and open questions.

### 1.4 Project Scope

**In scope for version 1:**

- Upload and local parsing of PDF, DOCX and PPTX material.
- Local chunking, local embedding computation and local vector storage.
- Grounded question answering over a selected project folder, with references to the source document and page or slide.
- Generation of single-choice tests from the material of a project folder.
- Test taking, submission and scoring.
- A derived knowledge level and basic statistics per project folder and overall.
- Local persistence of all data on the machine where the application runs.
- A Russian-language interface and Russian-language model output.
- Open-source distribution.

**Out of scope for version 1:**

- Conversational tutoring, adaptive explanations and long-term pedagogical dialogue (roadmap item F-7).
- Generation of learning content that is not present in the uploaded material.
- Document formats other than PDF, DOCX and PPTX.
- Optical character recognition for scanned or image-only documents.
- Question types other than single choice (multiple choice, true/false, free text, matching).
- User accounts, authentication, cloud synchronization and multi-device access.
- Multi-user, classroom, teacher or collaboration features.
- Any server-side or shared database component.

### 1.5 References

- IEEE 830-1998 style, followed for the structure of this document.
- OpenRouter API documentation, for the model provider interface and its free-tier request quota.
- sentence-transformers documentation, for local embedding models.
- Chroma documentation, for the local persistent vector store.
- Project source repository, README and contribution guide.
- Open-source license text (to be selected; see issue I-7).

---

## 2. Overall Description

### 2.1 Product Perspective

The product is a new, self-contained application. It is not an extension of an existing system and it has no server-side counterpart.

Its architecture is a local retrieval-augmented generation pipeline:

1. The learner uploads a document; text is extracted locally by format-specific parsers.
2. The extracted text is split into chunks and each chunk is embedded locally with a sentence-transformers model.
3. Embeddings and chunk metadata are stored locally in Chroma, persisted to disk.
4. A question triggers a local similarity search restricted to the selected project folder; only the top-k retrieved chunks are placed in the model request.
5. A remote model, reached through OpenRouter, produces the answer or the test items.
6. Results, attempts and derived statistics are written to local storage.

The interface is served locally and opened in the learner's browser at a loopback address. The application has no central infrastructure, no shared data store and no notion of a remote account.

The only external dependency at run time is the model provider. Embedding, retrieval, storage and progress tracking work without network access.

### 2.2 Product Features

| ID | Feature | Priority |
|----|---------|----------|
| F-1 | Material ingestion and local indexing | High |
| F-2 | Grounded question answering | High |
| F-3 | Single-choice test generation | High |
| F-4 | Test taking, submission and scoring | High |
| F-5 | Local persistence of the learner's data | High |
| F-6 | Statistics and knowledge level | High |
| F-7 | Conversational tutoring (future version only) | Low (roadmap) |

### 2.3 User Classes and Characteristics

**Learner** (primary and only operational role). A student or independent learner who already has study material and wants to understand it and verify understanding. Assumed characteristics: basic digital literacy, ability to install and start a local application, no subject expertise required from the system's side, Russian-speaking. The learner owns all material in the application and is solely responsible for creating and deleting it.

**Contributor**. An open-source developer who reads the code, runs it locally and submits changes. Assumed characteristics: programming experience, familiarity with Python, local web applications and retrieval pipelines.

No administrative role exists. There are no privileges, no approvals and no per-user access control: everyone who runs the application has full control over its local data. This is an accepted design decision, not an omission.

### 2.4 Operating Environment

- **Client machine:** a personal computer running Windows, macOS or Linux.
- **Interface:** a locally served web interface opened in a modern browser at a loopback address (localhost).
- **Runtime:** a local application process that performs parsing, chunking, embedding, retrieval and storage.
- **Local storage:** a persistent on-disk vector store for embeddings and chunk metadata, plus local records of attempts and statistics.
- **Network:** required only to reach the model provider; the application otherwise functions offline.

### 2.5 Design and Implementation Constraints

- **Grounding constraint.** Answers and test items shall be derived only from the material in the selected project folder. General model knowledge shall not be offered as content of the material.
- **Local-first constraint.** All learner data, including uploaded documents and derived artifacts, remains on the machine where the application runs. There is no cloud storage of documents.
- **Data-minimizing constraint.** The model request carries only the retrieved top-k chunks, never a complete document, so document size does not affect the model request size.
- **Format constraint.** Parsing covers text-extractable PDF, DOCX and PPTX only. No OCR is performed.
- **Local indexing constraint.** Embeddings are computed locally with sentence-transformers, and vectors are stored locally in Chroma. Neither component imposes a hard document-size limit; indexing time, memory use and disk use scale with the material and with the learner's hardware.
- **Upload-size constraint.** A size limit is enforced at the receiving layer of the local application (backend, web server or proxy), is independent of the model and is configurable there.
- **Provider constraint.** The model is reached through OpenRouter on the free tier, whose request quota is small (currently on the order of thirty free requests). The design shall therefore treat model calls as a scarce resource.
- **Language constraint.** The interface and the model output are Russian in version 1.
- **Question-type constraint.** Test items have exactly one correct option in version 1.
- **Single-user constraint.** The application serves one learner at a time on one machine; no concurrency, session management or access control is required.

### 2.6 User Documentation

- A Russian quick-start guide covering installation, starting the application, uploading material, asking questions and running a test.
- A README in the source repository with prerequisites, setup steps, configuration of the model provider key.
- A contribution guide for open-source contributors.
- In-product hints: supported formats, the configured upload-size limit, an explanation of what is sent to the external provider, and the meaning of the displayed knowledge level.

### 2.7 Assumptions and Dependencies

- The learner has a machine with sufficient memory and disk space for the embedding model and the local vector store.
- The learner can obtain and configure an OpenRouter API key.
- Uploaded documents contain extractable text; scanned documents are outside the supported scope.
- The model provider is reachable over the internet and its free-tier quota is sufficient for the learner's typical usage pattern.
- The learner accepts that retrieved fragments of their material are transmitted to the model provider.
- The learner is the only person with access to the machine and accepts responsibility for the material stored there.
- The embedding model is downloaded once, at first use or at installation, and is cached locally afterwards.

---

## 3. System Features

### 3.1 F-1 Material Ingestion and Local Indexing

**Description and priority.** The learner brings their own material into the application and the material becomes searchable. **High priority:** without ingestion no other feature can function.

**Stimulus/Response sequences.**

| Stimulus | Response |
|----------|----------|
| The learner creates a project folder and selects a file for upload. | The application validates the format and the configured size limit, extracts text, splits it into chunks, computes embeddings locally, writes them to the local vector store, and reports that the material is ready, together with page or slide count. |
| The learner uploads an unsupported file type. | The upload is rejected with a Russian message naming the supported formats. |
| The learner uploads a scanned document with no extractable text. | The application reports that no usable text was found, explains that scanned documents are not supported, and does not create an empty indexed material. |
| The learner deletes a material. | After confirmation, the document, its chunks, its embeddings, the questions generated from it and the related statistics are removed from local storage. |

**Functional requirements.**

- **FR-1.1** The system shall accept PDF, DOCX and PPTX files and shall reject other formats with a clear Russian message listing the supported formats.
- **FR-1.2** The system shall extract text while preserving page or slide numbers and heading structure, so that later references can point to a specific location.
- **FR-1.3** The system shall allow the learner to create a project folder and to place one or more materials in it.
- **FR-1.4** The system shall split extracted text into chunks suitable for retrieval and shall compute embeddings for each chunk locally.
- **FR-1.5** The system shall persist embeddings and chunk metadata in the local vector store so that indexing survives an application restart.
- **FR-1.6** The system shall enforce the upload-size limit of the receiving layer and shall report the limit and the exceeded size to the learner in Russian.
- **FR-1.7** The system shall display progress and completion state while indexing, and shall allow the learner to continue using other parts of the application during indexing.
- **FR-1.8** The system shall warn the learner when extraction yields little or no text, and shall not index such a document silently.
- **FR-1.9** The system shall allow deletion of a material together with all derived data, after explicit confirmation.
- **FR-1.10** The system shall report indexing failures in Russian with a recovery action, without leaving a partially indexed material marked as ready.

### 3.2 F-2 Grounded Question Answering

**Description and priority.** The learner asks about parts of the material that are unclear and receives an answer taken from that material. **High priority:** this is the core study interaction of version 1.

**Stimulus/Response sequences.**

| Stimulus | Response |
|----------|----------|
| The learner asks a question while a project folder is selected. | The application retrieves the top-k chunks from that folder, sends them to the model with a grounding instruction, and displays the answer with references to document and page or slide. |
| The learner asks about something the material does not cover. | The application states in Russian that the material does not contain the answer, instead of answering from general knowledge. |
| The learner asks a follow-up question in the same thread. | The application treats it as a continuation, using the same selected project folder and retaining the thread context. |
| The model provider rejects the request because the free-tier quota is exhausted. | The application informs the learner in Russian that the request quota is temporarily exhausted, preserves the question, and offers to retry later. |

**Functional requirements.**

- **FR-2.1** The system shall answer only from the material contained in the selected project folder.
- **FR-2.2** The system shall retrieve chunks by local similarity search restricted to the selected project folder, and shall send only the top-k retrieved chunks to the model.
- **FR-2.3** The system shall state in Russian that the requested information is absent from the material when retrieval returns no relevant content or the model cannot support an answer from the retrieved chunks.
- **FR-2.4** The system shall indicate, for every answer, the document and page or slide from which the answer was derived.
- **FR-2.5** The system shall support follow-up questions within a single question thread.
- **FR-2.6** The system shall display the learner's question and the answer in Russian, and shall request the model response in Russian.
- **FR-2.7** The system shall handle provider errors, timeouts and quota rejections without losing the learner's question, and shall present a Russian explanation with a retry option.
- **FR-2.8** The system shall show a visible progress state while an answer is being produced and shall not block the rest of the interface.
- **FR-2.9** The system shall not include the full text of any document in a model request.

### 3.3 F-3 Single-Choice Test Generation

**Description and priority.** The learner verifies understanding with a test generated from the material. **High priority:** assessment in version 1 is performed exclusively by tests.

**Stimulus/Response sequences.**

| Stimulus | Response |
|----------|----------|
| The learner requests a test for the selected project folder and specifies the number of questions. | The application retrieves representative chunks from the folder, asks the model for single-choice items grounded in those chunks, and presents the ready test for confirmation. |
| The learner discards one unsatisfactory question. | The application regenerates that question alone, keeping the rest of the test unchanged. |
| Generation fails or the quota is exhausted. | The application reports the failure in Russian and keeps the learner's test settings for a retry. |

**Functional requirements.**

- **FR-3.1** The system shall generate test items whose content is present in the material of the selected project folder.
- **FR-3.2** The system shall support single-choice questions with exactly one correct option; other question types are not required in version 1.
- **FR-3.3** The system shall let the learner choose the number of questions within a configured range.
- **FR-3.4** The system shall derive distractors from the material rather than from general knowledge, so that incorrect options are plausible and subject-relevant.
- **FR-3.5** The system shall store, for every question, a reference to the source fragment, document and page or slide.
- **FR-3.6** The system shall verify that generated items are well formed: exactly one correct option, four options per item, no duplicated options, unambiguous wording.
- **FR-3.7** The system shall allow regeneration of an individual question without discarding the rest of the test.
- **FR-3.8** The system shall report in Russian when generation produces too few valid items, and shall not silently shorten the test.

### 3.4 F-4 Test Taking, Submission and Scoring

**Description and priority.** The learner answers the test and receives a result. **High priority:** this is the only assessment mechanism in version 1.

**Stimulus/Response sequences.**

| Stimulus | Response |
|----------|----------|
| The learner starts a generated test. | The application presents all questions with their options, without revealing correct answers. |
| The learner presses the accept action before answering every question. | The action is unavailable, and the application indicates how many questions remain unanswered. |
| The learner answers every question and presses the accept action. | The attempt is scored, the result is shown with correct answers and source references, the attempt is stored, and the knowledge level and statistics are updated. |
| The learner starts a retake. | The application offers a new test on the same project folder and keeps earlier attempts in the history. |

**Functional requirements.**

- **FR-4.1** The system shall present all questions of a test on one flow, with one selectable option per question.
- **FR-4.2** The system shall not reveal correct answers or source references before submission.
- **FR-4.3** The system shall enable the accept action only when every question has an answer, and shall show the number of unanswered questions otherwise.
- **FR-4.4** The system shall score the attempt on submission and display the number and share of correct answers.
- **FR-4.5** The system shall display, after submission, the correct option and the source reference for each question.
- **FR-4.6** The system shall apply no pass or fail threshold; the result is expressed as correct answers and as a knowledge level.
- **FR-4.7** The system shall allow retakes of tests on the same project folder.
- **FR-4.8** The system shall store every submitted attempt, and shall not overwrite an earlier attempt with a later one.
- **FR-4.9** The system shall preserve an unsubmitted attempt within the current session so that an accidental page reload does not discard answers.

### 3.5 F-5 Local Persistence of the Learner's Data

**Description and priority.** Progress survives restarts and remains on the learner's machine. **High priority:** persistence is the basis of progress tracking and of the trust relationship with the learner.

**Stimulus/Response sequences.**

| Stimulus | Response |
|----------|----------|
| The learner closes and reopens the application. | Project folders, materials, indexed content, question history, attempts and statistics are restored as they were. |
| The application terminates unexpectedly during an operation. | Previously stored data remains consistent, and the interrupted operation is reported or safely repeatable. |

**Functional requirements.**

- **FR-5.1** The system shall store all learner data locally on the machine where the application runs.
- **FR-5.2** The system shall persist project folders, materials, chunks, embeddings, question threads, attempts and statistics across restarts.
- **FR-5.3** The system shall retain material and derived data until the learner deletes them.
- **FR-5.4** The system shall write state after each meaningful action, so that an unexpected termination cannot corrupt earlier data.
- **FR-5.5** The system shall not transmit stored documents or attempts to any party other than the retrieved fragments included in a model request.
- **FR-5.6** The system shall allow the learner to remove a project folder with all its materials and derived data after explicit confirmation.

### 3.6 F-6 Statistics and Knowledge Level

**Description and priority.** The learner sees whether a topic is closed or still requires study. **High priority:** with no pass threshold, the knowledge level is the only aggregate signal of learning progress.

**Stimulus/Response sequences.**

| Stimulus | Response |
|----------|----------|
| An attempt is submitted. | The statistics of the project folder and the overall statistics are recalculated and displayed. |
| The learner opens the statistics view. | The application shows attempts per project folder, correct-answer shares, the current knowledge level, and the materials or topics with the weakest results. |

**Functional requirements.**

- **FR-6.1** The system shall record for each attempt: project folder, date and time, number of questions, number of correct answers and share of correct answers.
- **FR-6.2** The system shall compute a knowledge level of at least 75% correct answers as **high**, and a level below 75% as **low**.
- **FR-6.3** The system shall display the knowledge level with a word (low or high) and an accompanying Russian explanation of its meaning, including the statement that a low level means the topic is not yet closed and requires further study.
- **FR-6.4** The system shall maintain a separate knowledge level per project folder and an aggregate level across all attempts.
- **FR-6.5** The system shall display the attempt history in chronological order with results per attempt.
- **FR-6.6** The system shall identify the questions answered incorrectly and present them with their source references, so the learner can return to the corresponding material.
- **FR-6.7** The system shall keep the knowledge-level computation isolated behind a single module, so the formula can be replaced by a more complex one in a future version without changing stored data or the interface contract.
- **FR-6.8** The system shall display statistics in Russian.

### 3.7 F-7 Conversational Tutoring (Future Version Only)

**Description and priority.** An adaptive tutoring dialogue in which the system explains material, paces questions, diagnoses misunderstandings and adjusts to the learner's demonstrated weaknesses over repeated sessions. **Low priority** for the present document: it is explicitly outside the scope of version 1 and is recorded only to keep the roadmap traceable.

**Rationale for deferral.** Version 1 tests the minimal hypothesis: whether grounded question answering plus generated tests is useful with user-supplied material. Adaptive dialogue adds state management, pedagogical strategy and substantially higher model usage, which conflicts with the free-tier request quota the project currently depends on.

**Functional requirements for the future version (not implemented in version 1).**

- **FR-7.1** The system shall conduct a multi-turn tutoring dialogue grounded in the selected project folder.
- **FR-7.2** The system shall adapt the sequence and depth of explanations to the learner's previous answers and identified weak areas.
- **FR-7.3** The system shall schedule follow-up questions on topics previously answered incorrectly.
- **FR-7.4** The system shall record tutoring sessions in the same local progress model as tests.

---

## 4. External Interface Requirements

### 4.1 User Interfaces

**Screens.**

| Screen | Content |
|--------|---------|
| **Start and library** | List of project folders, creation of a folder, upload of material, upload-size limit shown, material status (indexing, ready, failed). |
| **Question screen** | Project folder selector, question input, thread of questions and answers, source references per answer, retry action on provider errors. |
| **Test setup** | Project folder, number of questions, generation action. |
| **Test taking** | Questions with options, unanswered counter, accept action disabled until complete. |
| **Results** | Correct-answer share, per-question correct option and source reference, knowledge level with explanation. |
| **Statistics** | Attempts per folder, aggregate level, weak topics, history. |
| **Settings** | Model provider key, upload-size limit, embedding model selection, data deletion. |

**Interface requirements.**

- **UI-1** The interface shall be presented in Russian.
- **UI-2** The interface shall be served locally and opened in a modern browser at a loopback address.
- **UI-3** The interface shall operate with keyboard and mouse, and shall remain usable at browser zoom levels from 100% to 200%.
- **UI-4** The interface shall expose explicit states for loading, indexing, empty data, provider errors and quota exhaustion, each with a Russian message and a recovery action.
- **UI-5** The interface shall never display a fabricated answer as material content; unsupported answers shall be visually presented as an absence of information.
- **UI-6** The interface shall show, before the first upload, a short notice that retrieved fragments of uploaded material are sent to the external model provider.

### 4.2 Software Interfaces

- **SI-1 Model provider interface:** OpenRouter HTTP API over HTTPS, JSON payloads, bearer key authentication, free-tier models, request containing a system instruction, the retrieved chunks and the learner's question, response returned as text in Russian.
- **SI-2 Embedding interface:** a locally executed sentence-transformers model, chosen in settings, used for both indexing and query embedding; the same model shall be used for both to keep the vector space consistent.
- **SI-3 Vector store interface:** a local Chroma persistent collection, filtered by project folder at query time, returning the top-k chunks with metadata (document, page or slide, chunk index).
- **SI-4 Parsing interfaces:** PDF, DOCX and PPTX text extractors, invoked locally, returning text with page or slide and heading structure.
- **SI-5 Configuration interface:** a local configuration file or local settings store for the provider key, the upload-size limit, the embedding model and the top-k value, excluded from version control.
- **SI-6** All software components shall be versioned and their compatible versions recorded in the repository.

### 4.3 Hardware Interfaces

- **HW-1** The application shall run on x86-64 and ARM personal computers.
- **HW-2** The application shall operate without a GPU; CPU-only execution of the embedding model shall be supported.
- **HW-3** The application shall declare minimum requirements of about 8 GB of RAM and about 2 to 3 GB of free disk space for the embedding model and the local vector store.
- **HW-4** The application shall require a network interface for model requests only; all other functions shall operate without it.
- **HW-5** The application shall use no specialized hardware and no peripherals beyond keyboard, pointing device and display.

### 4.4 Communication Interfaces

- **CI-1** The application shall communicate externally only with the model provider, over HTTPS with TLS 1.2 or later.
- **CI-2** Authentication to the provider shall use a bearer key read from local configuration and never stored in the repository.
- **CI-3** The application shall apply a request timeout and one automatic retry for transient provider failures, and shall not retry requests rejected for quota exhaustion.
- **CI-4** The application shall interpret provider rate-limit and quota responses and shall translate them into Russian messages for the learner.
- **CI-5** The local interface shall bind to the loopback interface only and shall not be reachable from other machines on the network.
- **CI-6** The application shall not send telemetry, analytics or crash reports to any third party.
- **CI-7** The application shall not include full documents in outbound requests; only the retrieved fragments and the current question or test-generation instruction shall be transmitted.

---

## 5. Nonfunctional Requirements

### 5.1 Performance Requirements

- **NFR-1.1** Text extraction of a 50-page PDF shall complete within 30 seconds on reference hardware.
- **NFR-1.2** Indexing of 200 pages, including local embedding, shall complete within 120 seconds on reference hardware.
- **NFR-1.3** A similarity search restricted to one project folder shall return the top-k chunks within 1 second.
- **NFR-1.4** An answer shall be displayed within 20 seconds for a typical request, or a visible progress state shall be shown for as long as the request is pending.
- **NFR-1.5** Generation of 10 single-choice questions shall complete within 40 seconds.
- **NFR-1.6** The interface shall react to a learner interaction within 200 milliseconds, excluding model and indexing operations.
- **NFR-1.7** Indexing shall not block question answering on already indexed materials.
- **NFR-1.8** Memory use during indexing shall remain within the declared minimum hardware requirement for documents up to 200 pages.

### 5.2 Safety Requirements

- **NFR-2.1** The system shall not present general model knowledge as content of the learner's material; when retrieval yields no relevant chunk, the system shall state that the information is absent.
- **NFR-2.2** Deletion of a material or a project folder shall require explicit confirmation and shall remove all derived data, leaving no orphaned chunks, embeddings, questions or attempts.
- **NFR-2.3** The system shall write state after each meaningful action so that a crash cannot lose a submitted attempt or corrupt previously stored data.
- **NFR-2.4** The system shall report every error in Russian with a recovery action, and shall never terminate silently or present a partial result as complete.
- **NFR-2.5** The system shall inform the learner that fragments of uploaded material are transmitted to the external model provider, before the first request.
- **NFR-2.6** The system shall not evaluate the learner's answers other than by comparing the selected option with the correct option; it shall not produce free-form judgements of the learner.
- **NFR-2.7** The system shall be presented to the learner as a study aid, not as an authoritative source; the interface shall state that answers are derived only from the uploaded material and may inherit its errors.

### 5.3 Software Quality Attributes

- **NFR-3.1 Grounding accuracy.** In a sampled evaluation of at least 50 answers, at least 90% shall be supported by the cited fragment.
- **NFR-3.2 Modularity.** Ingestion, retrieval, generation, scoring and interface shall be separable modules with unit tests, so that the embedding model, the vector store and the model provider can be replaced independently.
- **NFR-3.3 Portability.** The application shall run on Windows, macOS and Linux from the same documented setup, apart from OS-specific installation notes.
- **NFR-3.4 Maintainability.** Modules shall be documented, configuration shall be externalized, and setup shall be reproducible from the repository.
- **NFR-3.5 Usability.** A new learner shall complete a first test within 10 minutes of installation without consulting external documentation.
- **NFR-3.6 Reliability.** Provider failure, network loss or an invalid key shall never corrupt local data or block access to previously indexed material.
- **NFR-3.7 Recoverability.** An interrupted indexing or generation operation shall be repeatable without duplicating stored data.
- **NFR-3.8 Scalability.** Statistics shall remain responsive with at least 50 attempts and 20 materials per project folder.
- **NFR-3.9 Testability.** Each functional requirement shall be verifiable through an automated or scripted check that does not depend on a live model provider, by substituting a recorded or stubbed response.
- **NFR-3.10 Quota efficiency.** A question or a test generation shall consume one model request; follow-up questions in an existing thread shall reuse thread context rather than re-sending the material.

### 5.4 Security Requirements

- **NFR-4.1** The provider key shall be stored in local configuration outside version control, shall be masked in the interface and shall never appear in logs.
- **NFR-4.2** The local interface shall bind to the loopback interface only, so that it is unreachable from the local network.
- **NFR-4.3** Logs shall contain no credentials and no document text; at most document identifiers, operation types and outcomes shall be logged.
- **NFR-4.4** The application shall perform no authentication and no authorization in version 1, because it is single-user and local; this decision and its risk shall be documented in the README.
- **NFR-4.5** The learner shall be able to inspect and remove all locally stored data, including documents, embeddings, threads, attempts and statistics.
- **NFR-4.6** Uploaded files shall be validated against their declared format and the configured size limit before parsing, and shall not be executed or interpreted as code.
- **NFR-4.7** Material stored on disk shall remain within the learner's own user profile, in a documented location.

---

## 6. Other Requirements

- **OR-1** The project shall be distributed as open-source software; the specific license is an open issue (I-7).
- **OR-2** The interface and the model output shall be Russian in version 1; the code, comments and repository documentation shall be in English to support contributors.
- **OR-3** The repository shall include a README, an installation guide, a configuration reference and a contribution guide.
- **OR-4** The knowledge-level formula shall be implemented as a replaceable module, since it is expected to become more complex in a later version.
- **OR-5** The project shall record its known limitations in the README: no OCR, no multi-user support, single-choice tests only, dependence on a small free-tier request quota, and dependence on the learner's hardware for indexing.

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **Material** | A document uploaded by the learner and used as the only permitted knowledge source. |
| **Project folder** | A learner-created container that groups materials and scopes all question answering, test generation and statistics. |
| **Chunk** | A text fragment produced by splitting a material; the unit retrieved and sent to the model. |
| **Embedding** | The numeric vector representation of a chunk, computed locally. |
| **Vector store** | The local persistent database of embeddings and chunk metadata. |
| **Retrieval** | The local similarity search that selects relevant chunks for a question or a test. |
| **Top-k** | The number of chunks returned by retrieval and included in a model request. |
| **Grounded answer** | An answer derived exclusively from retrieved chunks, with a reference to document and page or slide. |
| **Single-choice question** | A test item with four options and exactly one correct option. |
| **Attempt** | One submitted run of a test, with its score and answers. |
| **Knowledge level** | The derived indicator of the learner's command of a project folder, displayed as low or high; currently based on a 75% correct-answer boundary. |
| **Local-first** | A design in which documents, indices, progress and statistics remain on the learner's machine, while a remote model is used only for generation from retrieved fragments. |
| **Free-tier quota** | The limited number of requests available to the project through the free models of the model provider. |

---

## Appendix B: Analysis Models

### B.1 Actors and Use Cases

Primary actor: **Learner**. No secondary or administrative actors exist in version 1.

- **UC-1** Create project folder.
- **UC-2** Upload material, with includes: validate format, extract text, chunk, embed, store.
- **UC-3** Ask question about material, with includes: retrieve top-k, build grounded request, call model, render answer with source reference.
- **UC-4** Generate test, with includes: select representative chunks, request items, validate item structure.
- **UC-5** Take test, with includes: validate completeness, submit, score.
- **UC-6** View results and knowledge level.
- **UC-7** View statistics and attempt history.
- **UC-8** Delete material or project folder.
- **UC-9** Configure provider key, embedding model and upload-size limit.

### B.2 Data Entities

| Entity | Attributes |
|--------|------------|
| **Material** | identifier, project folder, file name, format, page or slide count, indexing status, upload date. |
| **Chunk** | identifier, material, page or slide, sequence number, text, embedding. |
| **Thread** | identifier, project folder, creation date, messages. |
| **Message** | thread, role (learner or assistant), text, cited chunks. |
| **Test** | identifier, project folder, creation date, question count. |
| **Question** | test, text, options, correct option, source reference. |
| **Attempt** | identifier, test, project folder, timestamp, answered items. |