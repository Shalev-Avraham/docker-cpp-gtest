# C++ Unit Tests with GoogleTest, CMake and Docker

[![CI](https://github.com/Shalev-Avraham/docker-cpp-gtest/actions/workflows/ci.yml/badge.svg)](https://github.com/Shalev-Avraham/docker-cpp-gtest/actions/workflows/ci.yml)

Containerized C++ and Python builds, so the code builds and its tests run the same way on any machine.

## Layout

```
cpp_app/                 a minimal C++ program built inside the gcc image
final_project/
├── cpp/                 math library + GoogleTest suite, built with CMake
│   ├── CMakeLists.txt   fetches GoogleTest v1.18.0 (a pinned release) with FetchContent, links runTests
│   ├── Dockerfile       gcc image + cmake → configure, build, run the tests
│   ├── math.h / math.cpp
│   └── test.cpp
├── py/                  a Python container with its dependencies pinned in requirements.txt
└── docker-compose.yml   builds and runs both services
```

## What it shows

- **Reproducible builds**: the toolchain lives in the image, not on the developer's machine.
- **CMake + GoogleTest**: the test framework is fetched at configure time from a pinned release tag, so every build uses the same version, and `runTests` links the library under test.
- **Multi-container setup** with Docker Compose.
- **CI**: GitHub Actions builds both images and runs the test container on every push and pull request. A failing test returns a non-zero exit code and turns the build red.

## Run it

```bash
cd final_project
docker compose build
docker compose run --rm gtest     # runs the GoogleTest suite
docker compose run --rm python
```

Screenshots of the runs are in [`Proof/`](Proof).
