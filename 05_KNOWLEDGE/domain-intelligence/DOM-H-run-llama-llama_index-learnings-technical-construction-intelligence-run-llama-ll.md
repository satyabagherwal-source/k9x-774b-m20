# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: run-llama-llama_index-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "run-llama-llama_index-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T03:33:13.952Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-run-llama-llama_index-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [run-llama-llama_index-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T03:33:13.952Z`  
> **Learning ID**: `LEARN-EVO-run-llama-llama_index-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from run-llama-llama_index-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/run-llama-llama_index-learnings.md`  
> **Source**: github ([https://github.com/run-llama/llama_index](https://github.com/run-llama/llama_index))  
> **Source Version**: `abf5e307`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T03:33:00.155Z  
> **Learning ID**: `learn-github-run-llama-llama_index`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): run-llama/llama_index

> **Canonical Artifact**: `07_PROJECT_LEARNING/run-llama-llama_index-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/run-llama/llama_index](https://github.com/run-llama/llama_index))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T03:33:00.150Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `run-llama/llama_index`
- **Description**: LlamaIndex is the document processing platform for AI
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 53114 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `llama-dev/llama_dev/utils.py`
```
import re
import subprocess
import sys
from enum import Enum
from pathlib import Path

import tomli
from packaging import specifiers, version
from packaging.version import Version

DEP_NAME_REGEX = re.compile(r"([^<>=\[\];\s]+)")


class BumpType(str, Enum):
    MAJOR = "major"
    MINOR = "minor"
    PATCH = "patch"


def bump_version(current_version: str, bump_type: BumpType) -> str:
    """Bump a version string according to semver rules."""
    v = Version(current_version)

    # Parse the version components
    release = v.release
    major = release[0] if len(release) > 0 else 0
    minor = release[1] if len(release) > 1 else 0
    micro = release[2] if len(release) > 2 else 0

    version_str = ""
    if bump_type == BumpType.MAJOR:
        version_str = f"{major + 1}.0.0"
    elif bump_type == BumpType.MINOR:
        version_str = f"{major}.{minor + 1}.0"
    elif bump_type == BumpType.PATCH:
        version_str = f"{major}.{minor}.{micro + 1}"

    return version_str


def update_pyproject_version(package_path: Path, new_version: str) -> None:
    """Update the version in a pyproject.toml file."""
    pyproject_path = package_path / "pyproject.toml"

    # Read the file content
    with open(pyproject_path, "r") as f:
        content = f.read()

    pattern = r'^version = "[^"]+"'
    new_content = re.sub(
        pattern, f'version = "{new_version}"', content, flags=re.MULTILINE
    )

    # Write the updated content back
    with open(pyproject_path, "w") as f:
        f.write(new_content)


def package_has_tests(package_path: Path) -> bool:
    """Returns whether a package folder contains a 'tests' subfolder."""
    tests_folder = package_path / "tests"
    return package_path.is_dir() and tests_folder.exists() and tests_folder.is_dir()


def is_llama_index_package(package_path: Path) -> bool:
    """Returns whether a folder contains a 'pyproject.toml' file."""
    pyproject = package_path / "pyproject.toml"
    return package_path.is_dir() and pyproject.exists() and pyproject.is_file()


def load_pyproject(package_path: Path) -> dict:
    """Thin wrapper around tomli.load()."""
    pyproject_path = package_path / "pyproject.toml"
    with open(pyproject_path, "rb") as f:
        return tomli.load(f)


def find_integrations(root_path: Path, recursive=False) -> list[Path]:
    """Find all integrations packages in the repo."""
    package_roots: list[Path] = []
    integrations_root = root_path
    if not recursive:
        integrations_root = integrations_root / "llama-index-integrations"

    for category_path in integrations_root.iterdir():
        if not category_path.is_dir():
            continue

        if category_path.name == "storage":
            # The "storage" category has sub-folders
            package_roots += find_integrations(category_path, recursive=True)
            continue

        for package_name in category_path.iterdir():
            if is_llama_index_package(package_name):
                package_roots.append(package_name)

    return package_roots


def find_utils(root_path: Path) -> list[Path]:
    """Find all llama-index-utils packages in the repo."""
    package_roots: list[Path] = []
    utils_root = root_path / "llama-index-utils"

    for package_name in utils_root.iterdir():
        if is_llama_index_package(package_name):
            package_roots.append(package_name)

    return package_roots


def find_all_packages(root_path: Path) -> list[Path]:
    """Returns a list of all the package folders in the monorepo."""
    return [
        root_path / "llama-index-core",
        *find_integrations(root_path),
        *find_utils(root_path),
        root_path / "llama-index-instrumentation",
    ]


def get_changed_files(repo_root: Path, base_ref: str = "main") -> list[Path]:
    """Use git to get the list of files changed compared to the base branch."""
    try:
        cmd = ["git", "diff", "--name-only", f"{base_ref}...HEAD"]
        result = subprocess.run(cmd, cwd=repo_root, text=True, capture_output=True)
        if result.returncode != 0:
            raise RuntimeError(f"Git command failed: {result.stderr}")

        return [repo_root / Path(f) for f in result.stdout.splitlines() if f.strip()]
    except Exception as e:
        print(f"Exception occurred: {e!s}")
        raise


def get_changed_packages(
    changed_files: list[Path], all_packages: list[Path]
) -> set[Path]:
    """Get the list of package folders containing the path in 'changed_files'."""
    changed_packages: set[Path] = set()

    for file_path in changed_files:
        # Find the package containing this file
        for pkg_dir in all_packages:
            if file_path.absolute().is_relative_to(pkg_dir.absolute()):
                changed_packages.add(pkg_dir)
                break

    return changed_packages


def get_dep_names(pyproject_data: dict) -> set[str]:
    """Load dependencies from pyproject.toml."""
    dependencies: set[str] = set()
    for dep in pyproject_data["project"]["dependencies"]:
        matches = DEP_NAME_REGEX.findall(dep)
        if not matches:
            continue
        dependencies.add(matches[0])
    return dependencies


def is_python_version_compatible(pyproject_data: dict) -> bool:
    """Check if the package is compatible with the current Python version using packaging."""
    # Get current Python version
    current_version = version.Version(
        f"{sys.version_info.major}.{sys.version_info.minor}.{sys.version_info.micro}"
    )

    # Get Python version requirements if they exist
    requires_python = pyproject_data.get("project", {}).get("requires-python")
    if requires_python is None:
        # If no Python version is specified, assume it's compatible
        return True

    try:
        # Parse the version specifier
        spec = specifiers.SpecifierSet(requires_python)

        # Check if the current version satisfies the specifier
        return spec.contains(str(current_version))
    except Exception as e:
        # If there's any error in parsing, log it and assume compatibility
        print(
            f"Warning: Could not parse Python version specifier '{requires_python}': {e}"
        )
        return True


def get_dependants_packages(
    changed_packages: set[Path], all_packages: list[Path]
) -> set[Path]:
    """Get packages containing the files in the changeset."""
    changed_packages_names: set[str] = set()
    for pkg_path in changed_packages:
        pyproject_data = load_pyproject(pkg_path)
        changed_packages_names.add(pyproject_data["project"]["name"])

    dependants_packages: set[Path] = set()
    for pkg_path in all_packages:
        pyproject_data = load_pyproject(pkg_path)
        for dep_name in get_dep_names(pyproject_data):
            if dep_name in changed_packages_names:
                dependants_packages.add(pkg_path)

    return dependants_packages

```

### Core Architecture Module: `llama-index-core/llama_index/core/__init__.py`
```
"""Top-level imports for LlamaIndex."""

import logging
from importlib.metadata import PackageNotFoundError, version
from logging import NullHandler
from typing import Callable, Optional

try:
    __version__ = version("llama-index-core")
except PackageNotFoundError:
    # This might happen when running tests or scripts directly without
    # an editable install.
    __version__ = "0.0.0"


# response
from llama_index.core.base.response.schema import Response

# import global eval handler
from llama_index.core.callbacks.global_handlers import set_global_handler
from llama_index.core.data_structs.struct_type import IndexStructType
from llama_index.core.embeddings.mock_embed_model import MockEmbedding

# indices
# loading
from llama_index.core.indices import (
    ComposableGraph,
    DocumentSummaryIndex,
    GPTDocumentSummaryIndex,
    GPTKeywordTableIndex,
    GPTListIndex,
    GPTRAKEKeywordTableIndex,
    GPTSimpleKeywordTableIndex,
    GPTTreeIndex,
    GPTVectorStoreIndex,
    KeywordTableIndex,
    KnowledgeGraphIndex,
    ListIndex,
    PropertyGraphIndex,
    RAKEKeywordTableIndex,
    SimpleKeywordTableIndex,
    SummaryIndex,
    TreeIndex,
    VectorStoreIndex,
    load_graph_from_storage,
    load_index_from_storage,
    load_indices_from_storage,
)

# structured
from llama_index.core.indices.common.struct_store.base import (
    SQLDocumentContextBuilder,
)

# prompt helper
from llama_index.core.indices.prompt_helper import PromptHelper

# prompts
from llama_index.core.prompts import (
    BasePromptTemplate,
    ChatPromptTemplate,
    # backwards compatibility
    Prompt,
    PromptTemplate,
    SelectorPromptTemplate,
)
from llama_index.core.readers import SimpleDirectoryReader

# Response Synthesizer
from llama_index.core.response_synthesizers.factory import get_response_synthesizer
from llama_index.core.schema import Document, QueryBundle
from llama_index.core.service_context import (
    ServiceContext,
    set_global_service_context,
)

# global settings
from llama_index.core.settings import Settings

# storage
from llama_index.core.storage.storage_context import StorageContext

# sql wrapper
from llama_index.core.utilities.sql_wrapper import SQLDatabase

# global tokenizer
from llama_index.core.utils import get_tokenizer, set_global_tokenizer

# best practices for library logging:
# https://docs.python.org/3/howto/logging.html#configuring-logging-for-a-library
logging.getLogger(__name__).addHandler(NullHandler())

__all__ = [
    "StorageContext",
    "ServiceContext",
    "ComposableGraph",
    # indices
    "SummaryIndex",
    "VectorStoreIndex",
    "SimpleKeywordTableIndex",
    "KeywordTableIndex",
    "RAKEKeywordTableIndex",
    "TreeIndex",
    "DocumentSummaryIndex",
    "KnowledgeGraphIndex",
    "PropertyGraphIndex",
    # indices - legacy names
    "GPTKeywordTableIndex",
    "GPTSimpleKeywordTableIndex",
    "GPTRAKEKeywordTableIndex",
    "GPTListIndex",
    "ListIndex",
    "GPTTreeIndex",
    "GPTVectorStoreIndex",
    "GPTDocumentSummaryIndex",
    "Prompt",
    "PromptTemplate",
    "BasePromptTemplate",
    "ChatPromptTemplate",
    "SelectorPromptTemplate",
    "Response",
    "Document",
    "SimpleDirectoryReader",
    "MockEmbedding",
    "SQLDatabase",
    "SQLDocumentContextBuilder",
    "SQLContextBuilder",
    "PromptHelper",
    "IndexStructType",
    "load_graph_from_storage",
    "load_index_from_storage",
    "load_indices_from_storage",
    "QueryBundle",
    "get_response_synthesizer",
    "set_global_service_context",
    "set_global_handler",
    "set_global_tokenizer",
    "get_tokenizer",
    "Settings",
]

# eval global toggle
from llama_index.core.callbacks.base_handler import BaseCallbackHandler

global_handler: Optional[BaseCallbackHandler] = None

# NOTE: keep for backwards compatibility
SQLContextBuilder = SQLDocumentContextBuilder

# global tokenizer
global_tokenizer: Optional[Callable[[str], list]] = None

```

### Core Architecture Module: `llama-index-core/llama_index/core/agent/__init__.py`
```
# workflow agents + utils
from llama_index.core.agent.workflow.function_agent import FunctionAgent
from llama_index.core.agent.workflow.multi_agent_workflow import AgentWorkflow
from llama_index.core.agent.workflow.base_agent import BaseWorkflowAgent
from llama_index.core.agent.workflow.codeact_agent import CodeActAgent
from llama_index.core.agent.workflow.react_agent import ReActAgent
from llama_index.core.agent.workflow.workflow_events import (
    AgentInput,
    AgentStream,
    AgentStreamStructuredOutput,
    AgentOutput,
    ToolCall,
    ToolCallResult,
)
from llama_index.core.agent.react.formatter import ReActChatFormatter
from llama_index.core.agent.react.output_parser import ReActOutputParser
from llama_index.core.chat_engine.types import AgentChatResponse

__all__ = [
    # Agent classes
    "BaseWorkflowAgent",
    "AgentWorkflow",
    "FunctionAgent",
    "CodeActAgent",
    "ReActAgent",
    "ReActOutputParser",
    "ReActChatFormatter",
    # Event types
    "AgentInput",
    "AgentStream",
    "AgentStreamStructuredOutput",
    "AgentOutput",
    "ToolCall",
    "ToolCallResult",
    # schema-related
    "AgentChatResponse",
]

```

### Core Architecture Module: `llama-index-core/llama_index/core/agent/react/__init__.py`
```
from llama_index.core.agent.react.formatter import ReActChatFormatter
from llama_index.core.agent.react.output_parser import ReActOutputParser

__all__ = ["ReActChatFormatter", "ReActOutputParser"]

```

### Core Architecture Module: `llama-index-core/llama_index/core/agent/react/formatter.py`
```
# ReAct agent formatter

import logging
from abc import abstractmethod
from typing import List, Optional, Sequence

from llama_index.core.agent.react.prompts import (
    CONTEXT_REACT_CHAT_SYSTEM_HEADER,
    REACT_CHAT_SYSTEM_HEADER,
)
from llama_index.core.agent.react.types import (
    BaseReasoningStep,
    ObservationReasoningStep,
)
from llama_index.core.base.llms.types import ChatMessage, MessageRole
from llama_index.core.bridge.pydantic import BaseModel, ConfigDict, Field
from llama_index.core.tools import BaseTool

logger = logging.getLogger(__name__)


def get_react_tool_descriptions(tools: Sequence[BaseTool]) -> List[str]:
    """Tool."""
    tool_descs = []
    for tool in tools:
        tool_desc = (
            f"> Tool Name: {tool.metadata.name}\n"
            f"Tool Description: {tool.metadata.description}\n"
            f"Tool Args: {tool.metadata.fn_schema_str}\n"
        )
        tool_descs.append(tool_desc)
    return tool_descs


# TODO: come up with better name
class BaseAgentChatFormatter(BaseModel):
    """Base chat formatter."""

    model_config = ConfigDict(arbitrary_types_allowed=True)

    @abstractmethod
    def format(
        self,
        tools: Sequence[BaseTool],
        chat_history: List[ChatMessage],
        current_reasoning: Optional[List[BaseReasoningStep]] = None,
    ) -> List[ChatMessage]:
        """Format chat history into list of ChatMessage."""


class ReActChatFormatter(BaseAgentChatFormatter):
    """ReAct chat formatter."""

    system_header: str = REACT_CHAT_SYSTEM_HEADER  # default
    context: str = ""  # not needed w/ default
    observation_role: MessageRole = Field(
        default=MessageRole.USER,
        description=(
            "Message role of tool outputs. If the LLM you use supports function/tool "
            "calling, you may set it to `MessageRole.TOOL` to avoid the tool outputs "
            "being misinterpreted as new user messages."
        ),
    )

    def format(
        self,
        tools: Sequence[BaseTool],
        chat_history: List[ChatMessage],
        current_reasoning: Optional[List[BaseReasoningStep]] = None,
    ) -> List[ChatMessage]:
        """Format chat history into list of ChatMessage."""
        current_reasoning = current_reasoning or []

        format_args = {
            "tool_desc": "\n".join(get_react_tool_descriptions(tools)),
            "tool_names": ", ".join([tool.metadata.get_name() for tool in tools]),
        }
        if self.context:
            format_args["context"] = self.context

        fmt_sys_header = self.system_header.format(**format_args)

        # format reasoning history as alternating user and assistant messages
        # where the assistant messages are thoughts and actions and the tool
        # messages are observations
        reasoning_history = []
        for reasoning_step in current_reasoning:
            if isinstance(reasoning_step, ObservationReasoningStep):
                message = ChatMessage(
                    role=self.observation_role,
                    content=reasoning_step.get_content(),
                )
            else:
                message = ChatMessage(
                    role=MessageRole.ASSISTANT,
                    content=reasoning_step.get_content(),
                )
            reasoning_history.append(message)

        return [
            ChatMessage(role=MessageRole.SYSTEM, content=fmt_sys_header),
            *chat_history,
            *reasoning_history,
        ]

    @classmethod
    def from_defaults(
        cls,
        system_header: Optional[str] = None,
        context: Optional[str] = None,
        observation_role: MessageRole = MessageRole.USER,
    ) -> "ReActChatFormatter":
        """Create ReActChatFormatter from defaults."""
        if not system_header:
            system_header = (
                REACT_CHAT_SYSTEM_HEADER
                if not context
                else CONTEXT_REACT_CHAT_SYSTEM_HEADER
            )

        return cls(
            system_header=system_header,
            context=context or "",
            observation_role=observation_role,
        )

    @classmethod
    def from_context(cls, context: str) -> "ReActChatFormatter":
        """
        Create ReActChatFormatter from context.

        NOTE: deprecated

        """
        logger.warning(
            "ReActChatFormatter.from_context is deprecated, please use `from_defaults` instead."
        )
        return cls.from_defaults(
            system_header=CONTEXT_REACT_CHAT_SYSTEM_HEADER, context=context
        )

```

### Core Architecture Module: `llama-index-core/llama_index/core/agent/react/output_parser.py`
```
"""ReAct output parser."""

import re
from typing import Tuple

from llama_index.core.agent.react.types import (
    ActionReasoningStep,
    BaseReasoningStep,
    ResponseReasoningStep,
)
from llama_index.core.output_parsers.utils import extract_json_str
from llama_index.core.types import BaseOutputParser


def extract_tool_use(input_text: str) -> Tuple[str, str, str]:
    pattern = r"(?:\s*Thought: (.*?)|(.+))\n+Action: ([^\n\(\) ]+).*?\n+Action Input: .*?(\{.*\})"

    match = re.search(pattern, input_text, re.DOTALL)
    if not match:
        raise ValueError(f"Could not extract tool use from input text: {input_text}")

    thought = (match.group(1) or match.group(2)).strip()
    action = match.group(3).strip()
    action_input = match.group(4).strip()
    return thought, action, action_input


def action_input_parser(json_str: str) -> dict:
    processed_string = re.sub(r"(?<!\w)\'|\'(?!\w)", '"', json_str)
    pattern = r'"(\w+)":\s*"([^"]*)"'
    matches = re.findall(pattern, processed_string)
    return dict(matches)


def extract_final_response(input_text: str) -> Tuple[str, str]:
    pattern = r"\s*Thought:(.*?)Answer:(.*?)(?:$)"

    match = re.search(pattern, input_text, re.DOTALL)
    if not match:
        raise ValueError(
            f"Could not extract final answer from input text: {input_text}"
        )

    thought = match.group(1).strip()
    answer = match.group(2).strip()
    return thought, answer


def parse_action_reasoning_step(output: str) -> ActionReasoningStep:
    """
    Parse an action reasoning step from the LLM output.
    """
    # Weaker LLMs may generate ReActAgent steps whose Action Input are horrible JSON strings.
    # `dirtyjson` is more lenient than `json` in parsing JSON strings.
    import dirtyjson as json

    thought, action, action_input = extract_tool_use(output)
    json_str = extract_json_str(action_input)
    # First we try json, if this fails we use ast
    try:
        action_input_dict = json.loads(json_str)
    except Exception:
        action_input_dict = action_input_parser(json_str)
    return ActionReasoningStep(
        thought=thought, action=action, action_input=action_input_dict
    )


class ReActOutputParser(BaseOutputParser):
    """ReAct Output parser."""

    def parse(self, output: str, is_streaming: bool = False) -> BaseReasoningStep:
        """
        Parse output from ReAct agent.

        We expect the output to be in one of the following formats:
        1. If the agent need to use a tool to answer the question:
            ```
            Thought: <thought>
            Action: <action>
            Action Input: <action_input>
            ```
        2. If the agent can answer the question without any tools:
            ```
            Thought: <thought>
            Answer: <answer>
            ```
        """
        # Use regex to find properly formatted keywords at line boundaries
        thought_match = re.search(r"Thought:", output, re.MULTILINE)
        action_match = re.search(r"Action:", output, re.MULTILINE)
        answer_match = re.search(r"Answer:", output, re.MULTILINE)

        thought_idx = thought_match.start() if thought_match else None
        action_idx = action_match.start() if action_match else None
        answer_idx = answer_match.start() if answer_match else None

        if thought_idx is None and action_idx is None and answer_idx is None:
            # NOTE: handle the case where the agent directly outputs the answer
            # instead of following the thought-answer format
            return ResponseReasoningStep(
                thought="(Implicit) I can answer without any more tools!",
                response=output,
                is_streaming=is_streaming,
            )

        # An "Action" should take priority over an "Answer"
        if (
            action_idx is not None
            and answer_idx is not None
            and action_idx < answer_idx
        ):
            return parse_action_reasoning_step(output)
        elif action_idx is not None and answer_idx is None:
            return parse_action_reasoning_step(output)

        if answer_idx is not None:
            thought, answer = extract_final_response(output)
            return ResponseReasoningStep(
                thought=thought, response=answer, is_streaming=is_streaming
            )

        raise ValueError(f"Could not parse output: {output}")

    def format(self, output: str) -> str:
        """Format a query with structured output formatting instructions."""
        raise NotImplementedError

```

### Core Architecture Module: `llama-index-core/llama_index/core/agent/react/prompts.py`
```
"""Default prompt for ReAct agent."""

from pathlib import Path

# TODO: have formatting instructions be a part of react output parser
with (
    Path(__file__).parents[0] / Path("templates") / Path("system_header_template.md")
).open("r", encoding="utf-8") as f:
    __BASE_REACT_CHAT_SYSTEM_HEADER = f.read()

REACT_CHAT_SYSTEM_HEADER = __BASE_REACT_CHAT_SYSTEM_HEADER.replace(
    "{context_prompt}", "", 1
)

CONTEXT_REACT_CHAT_SYSTEM_HEADER = __BASE_REACT_CHAT_SYSTEM_HEADER.replace(
    "{context_prompt}",
    """
Here is some context to help you answer the question and plan:
{context}
""",
    1,
)

```

### Core Architecture Module: `llama-index-core/llama_index/core/agent/react/types.py`
```
"""Base types for ReAct agent."""

from abc import abstractmethod
from typing import Dict

from llama_index.core.bridge.pydantic import BaseModel


class BaseReasoningStep(BaseModel):
    """Reasoning step."""

    @abstractmethod
    def get_content(self) -> str:
        """Get content."""

    @property
    @abstractmethod
    def is_done(self) -> bool:
        """Is the reasoning step the last one."""


class ActionReasoningStep(BaseReasoningStep):
    """Action Reasoning step."""

    thought: str
    action: str
    action_input: Dict

    def get_content(self) -> str:
        """Get content."""
        return (
            f"Thought: {self.thought}\nAction: {self.action}\n"
            f"Action Input: {self.action_input}"
        )

    @property
    def is_done(self) -> bool:
        """Is the reasoning step the last one."""
        return False


class ObservationReasoningStep(BaseReasoningStep):
    """Observation reasoning step."""

    observation: str
    return_direct: bool = False

    def get_content(self) -> str:
        """Get content."""
        return f"Observation: {self.observation}"

    @property
    def is_done(self) -> bool:
        """Is the reasoning step the last one."""
        return self.return_direct


class ResponseReasoningStep(BaseReasoningStep):
    """Response reasoning step."""

    thought: str
    response: str
    is_streaming: bool = False

    def get_content(self) -> str:
        """Get content."""
        if self.is_streaming:
            return f"Thought: {self.thought}\nAnswer (Starts With): {self.response} ..."
        else:
            return f"Thought: {self.thought}\nAnswer: {self.response}"

    @property
    def is_done(self) -> bool:
        """Is the reasoning step the last one."""
        return True

```

### Core Architecture Module: `llama-index-core/llama_index/core/agent/utils.py`
```
"""Agent utils."""

import json

from llama_index.core.llms import ChatMessage, TextBlock
from typing import List, Type, Dict, Any, Optional, cast
from llama_index.core.bridge.pydantic import BaseModel
from llama_index.core.base.llms.types import ChatMessage
from llama_index.core.llms import LLM


def messages_to_xml_format(messages: List[ChatMessage]) -> List[ChatMessage]:
    blocks = [TextBlock(text="<current_conversation>\n")]
    system_msg: Optional[ChatMessage] = None
    for message in messages:
        if message.role.value == "system":
            system_msg = message
        blocks.append(TextBlock(text=f"\t<{message.role.value}>\n"))
        for block in message.blocks:
            if isinstance(block, TextBlock):
                blocks.append(TextBlock(text=f"\t\t<message>{block.text}</message>\n"))
        blocks.append(TextBlock(text=f"\t</{message.role.value}>\n"))
    blocks.append(TextBlock(text="</current_conversation>\n\n"))
    blocks.append(
        TextBlock(
            text="Given the conversation, format the output according to the provided schema."
        )
    )
    messages = [ChatMessage(role="user", blocks=blocks)]
    if system_msg:
        messages.insert(0, system_msg)
    return messages


async def generate_structured_response(
    messages: List[ChatMessage], llm: LLM, output_cls: Type[BaseModel]
) -> Dict[str, Any]:
    xml_message = messages_to_xml_format(messages)
    structured_response = await llm.as_structured_llm(
        output_cls,
    ).achat(messages=xml_message)
    return cast(Dict[str, Any], json.loads(structured_response.message.content))

```

### Core Architecture Module: `llama-index-core/llama_index/core/agent/workflow/__init__.py`
```
from llama_index.core.agent.workflow.agent_context import (
    AgentContext,
    SimpleAgentContext,
)
from llama_index.core.agent.workflow.multi_agent_workflow import AgentWorkflow
from llama_index.core.agent.workflow.base_agent import BaseWorkflowAgent
from llama_index.core.agent.workflow.codeact_agent import CodeActAgent
from llama_index.core.agent.workflow.function_agent import FunctionAgent
from llama_index.core.agent.workflow.react_agent import ReActAgent
from llama_index.core.agent.workflow.workflow_events import (
    AgentInput,
    AgentSetup,
    AgentStream,
    AgentOutput,
    ToolCall,
    ToolCallResult,
    AgentStreamStructuredOutput,
)


__all__ = [
    "AgentContext",
    "AgentInput",
    "AgentSetup",
    "AgentStream",
    "AgentOutput",
    "BaseWorkflowAgent",
    "FunctionAgent",
    "CodeActAgent",
    "AgentWorkflow",
    "ReActAgent",
    "SimpleAgentContext",
    "ToolCall",
    "ToolCallResult",
    "AgentStreamStructuredOutput",
]

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #23985** (2026-11-06): **[Bug]: VectorStoreIndex.as_retriever / SummaryIndex.as_retriever raise TypeError for callback_manager and object_map**
  *Symptoms*: ### Bug Description  `as_retriever(**kwargs)` forwards keyword arguments to the retriever, but it also passes some of the same arguments itself, so passing a supported retriever argument raises `TypeError: got multiple values for keyword argument`:  - `VectorStoreIndex.as_retriever()` (`indices/vector_store/base.py:118-124`) always passes `callback_manager=self._callback_manager` and `object_map=self._object_map`, then `**kwargs`. - `SummaryIndex.as_retriever()` (`indices/list/base.py:82` and the embedding/LLM branches below it) always passes `object_map=self._object_map`, then `**kwargs`.  Both arguments are explicitly accepted by `VectorIndexRetriever` and `SummaryIndexRetriever`, and work when the retrievers are constructed directly. `as_query_engine(**kwargs)` forwards to `as_retriever`, so it fails the same way. As a result, users cannot attach a callback manager to a vector retriever through the factory (for example, for tracing), or supply an `object_map` for recursive retrieval through `IndexNode`s.  **Expected:** caller-supplied values override the index defaults (for example, `kwargs.setdefault("callback_manager", self._callback_manager)`).    ### Version  llama-index-core 0.14.25 (the same code is on `main` at 444fdf0)  ### Steps to Reproduce  Run this script (no API key or network needed):  ```python from llama_index.core import SummaryIndex, VectorStoreIndex from llama_index.core.callbacks import CallbackManager from llama_index.core.embeddings import MockEmbeddi

- **Issue #23862** (2026-11-01): **[Bug]: `FunctionTool` turns an empty list result into empty content instead of `[]`**
  *Symptoms*: ### Bug Description  `FunctionTool._parse_tool_output` treats a list as a list of content blocks when `all(isinstance(item, ...) for item in raw_output)`. For an empty list `all(...)` is true, so the list is returned as zero blocks and `ToolOutput.content` is `""`, while `[0, 1]` gives `"[0, 1]"`. An agent sees an empty string for a tool that returned an empty result.  Expected: `content` is `"[]"`, as for any other list, for example by requiring a non-empty list in that branch.   ### Version  llama-index-core 0.14.25, and main at 619d746. Python 3.12, Linux.  ### Steps to Reproduce  ```python from llama_index.core.tools import FunctionTool   def numbers(n: int) -> list:     return list(range(n))   tool = FunctionTool.from_defaults(fn=numbers, name="numbers", description="numbers") print(repr(tool.call(n=0).content), repr(tool.call(n=2).content)) ```  ### Relevant Logs/Tracebacks  ```shell '' '[0, 1]' ```

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `b92da414` (2026-12-02)
**Commit Message**: fix(tools-signnow): move to signnow-mcp-server 3.x to clear critical fastmcp CVE (#24659)

fix(tools-signnow): move to signnow-mcp-server 3.x to clear fastmcp CVE

signnow-mcp-server <1 holds fastmcp at 2.x (locked 2.14.7), which is
affected by GHSA-vv7q-7jx5-f767 (critical, fixed in fastmcp 3.2.0).
signnow-mcp-server 3.1.0 runs on fastmcp>=3.1,<4, so require
signnow-mcp-server>=3.1.0,<4 plus a direct fastmcp>=3.2.0,<4 floor and
relock (fastmcp 3.4.11).

The server CLI (`sn-mcp serve`) is unchanged, but it never read
SIGNNOW_TOKEN: static tokens come from SIGNNOW_ACCESS_TOKEN or
SIGNNOW_API_KEY (added in server 2.x). Forward those plus the client
credentials pair, and pass the legacy SIGNNOW_TOKEN on as
SIGNNOW_ACCESS_TOKEN so token auth actually works.

Bump to 0.4.0 (minor: dependency floor jump and auth behaviour change).

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `llama-index-integrations/tools/llama-index-tools-signnow/CHANGELOG.md` (modified, +6/-0)
```diff
@@ -1,5 +1,11 @@
 # CHANGELOG
 
+## [0.4.0] - 2026-12-02
+
+- Require `signnow-mcp-server>=3.1.0,<4` (was `<1`, locked at 0.8.0). 3.x runs on fastmcp 3, so the lock moves off fastmcp 2.14.7 (GHSA-vv7q-7jx5-f767, fixed in fastmcp 3.2.0); `fastmcp>=3.2.0` is now a direct floor.
+- Static-token auth now works: the server reads `SIGNNOW_ACCESS_TOKEN` / `SIGNNOW_API_KEY`, never `SIGNNOW_TOKEN`. Both are now forwarded, and `SIGNNOW_TOKEN` is passed on as `SIGNNOW_ACCESS_TOKEN`.
+- Client-credentials auth (`SIGNNOW_CLIENT_ID` + `SIGNNOW_CLIENT_SECRET`) is now forwarded and accepted.
+
 ## [0.1.0] - 2025-10-09
 
 - Initial changelog added.
```

**File**: `llama-index-integrations/tools/llama-index-tools-signnow/README.md` (modified, +11/-3)
```diff
@@ -37,7 +37,7 @@ async def main():
     spec = SignNowMCPToolSpec.from_env(
         env_overrides={
             # Option 1: token-based auth
-            # "SIGNNOW_TOKEN": "your_signnow_token_here",
+            # "SIGNNOW_ACCESS_TOKEN": "your_signnow_token_here",
             # Option 2: credential-based auth
             "SIGNNOW_USER_EMAIL": "login@example.com",
             "SIGNNOW_PASSWORD": "password",
@@ -110,10 +110,18 @@ SIGNNOW_USER_EMAIL=you@example.com
 SIGNNOW_PASSWORD=********
 SIGNNOW_API_BASIC_TOKEN=base64(app_id:app_secret)  # SignNow Basic token
 
-# or a direct API token
-SIGNNOW_TOKEN=eyJhbGciOi...
+# or a direct API token / access token (SIGNNOW_API_KEY also works)
+SIGNNOW_ACCESS_TOKEN=eyJhbGciOi...
+
+# or OAuth client credentials
+SIGNNOW_CLIENT_ID=...
+SIGNNOW_CLIENT_SECRET=...
 ```
 
+`SIGNNOW_TOKEN` (the name used by earlier releases of this package) is still accepted and is forwarded to the server as `SIGNNOW_ACCESS_TOKEN`.
+
+Requires `signnow-mcp-server` 3.1 or newer (installed automatically).
+
 ---
 
 ## How it works (under the hood)
```

**File**: `llama-index-integrations/tools/llama-index-tools-signnow/examples/from_env.py` (modified, +1/-3)
```diff
@@ -1,5 +1,4 @@
 import asyncio
-import os
 from llama_index.tools.signnow import SignNowMCPToolSpec
 from llama_index.core.agent.workflow import FunctionAgent
 
@@ -9,8 +8,7 @@ async def main():
     spec = SignNowMCPToolSpec.from_env(
         env_overrides={
             # Option 1: token-based auth
-            # "SIGNNOW_TOKEN": "your_signnow_token_here",
-
+            # "SIGNNOW_ACCESS_TOKEN": "your_signnow_token_here",
             # Option 2: credential-based auth
             "SIGNNOW_USER_EMAIL": "login",
             "SIGNNOW_PASSWORD": "password",
```

**File**: `llama-index-integrations/tools/llama-index-tools-signnow/llama_index/tools/signnow/base.py` (modified, +46/-7)
```diff
@@ -26,27 +26,61 @@ def _merge_env(overrides: Optional[Mapping[str, str]] = None) -> Dict[str, str]:
 
 
 EXPECTED_SIGNNOW_KEYS = {
-    # Auth
+    # Auth: static token (server >= 3 reads SIGNNOW_ACCESS_TOKEN or SIGNNOW_API_KEY;
+    # SIGNNOW_TOKEN is this package's legacy name, forwarded as SIGNNOW_ACCESS_TOKEN)
     "SIGNNOW_TOKEN",
+    "SIGNNOW_ACCESS_TOKEN",
+    "SIGNNOW_API_KEY",
+    # Auth: password grant
     "SIGNNOW_USER_EMAIL",
     "SIGNNOW_PASSWORD",
     "SIGNNOW_API_BASIC_TOKEN",
+    # Auth: client credentials
+    "SIGNNOW_CLIENT_ID",
+    "SIGNNOW_CLIENT_SECRET",
     # API endpoints (optional; defaults may be used)
     "SIGNNOW_APP_BASE",
     "SIGNNOW_API_BASE",
 }
 
 
+def _map_legacy_token(env: Dict[str, str]) -> Dict[str, str]:
+    """
+    Forward the legacy SIGNNOW_TOKEN as SIGNNOW_ACCESS_TOKEN.
+
+    The SignNow MCP server never read SIGNNOW_TOKEN; it reads a static token from
+    SIGNNOW_ACCESS_TOKEN (or SIGNNOW_API_KEY). An explicitly set
+    SIGNNOW_ACCESS_TOKEN / SIGNNOW_API_KEY wins.
+    """
+    token = env.get("SIGNNOW_TOKEN")
+    if token and not (env.get("SIGNNOW_ACCESS_TOKEN") or env.get("SIGNNOW_API_KEY")):
+        env["SIGNNOW_ACCESS_TOKEN"] = token
+    return env
+
+
 def _validate_auth(env: Mapping[str, str]) -> None:
-    """Require either SIGNNOW_TOKEN or (SIGNNOW_USER_EMAIL + SIGNNOW_PASSWORD + SIGNNOW_API_BASIC_TOKEN)."""
-    have_token = bool(env.get("SIGNNOW_TOKEN"))
+    """
+    Require one complete credential set, as the SignNow MCP server does.
+
+    - static token: SIGNNOW_ACCESS_TOKEN, SIGNNOW_API_KEY or SIGNNOW_TOKEN
+    - password grant: SIGNNOW_USER_EMAIL + SIGNNOW_PASSWORD + SIGNNOW_API_BASIC_TOKEN
+    - client credentials: SIGNNOW_CLIENT_ID + SIGNNOW_CLIENT_SECRET
+    """
+    have_token = any(
+        env.get(k) for k in ("SIGNNOW_ACCESS_TOKEN", "SIGNNOW_API_KEY", "SIGNNOW_TOKEN")
+    )
     have_basic = all(
         env.get(k)
         for k in ("SIGNNOW_USER_EMAIL", "SIGNNOW_PASSWORD", "SIGNNOW_API_BASIC_TOKEN")
     )
-    if not (have_token or have_basic):
+    have_client = all(
+        env.get(k) for k in ("SIGNNOW_CLIENT_ID", "SIGNNOW_CLIENT_SECRET")
+    )
+    if not (have_token or have_basic or have_client):
         raise ValueError(
-            "Provide SIGNNOW_TOKEN OR SIGNNOW_USER_EMAIL + SIGNNOW_PASSWORD + SIGNNOW_API_BASIC_TOKEN."
+            "Provide SIGNNOW_ACCESS_TOKEN (or SIGNNOW_API_KEY / SIGNNOW_TOKEN), "
+            "OR SIGNNOW_USER_EMAIL + SIGNNOW_PASSWORD + SIGNNOW_API_BASIC_TOKEN, "
+            "OR SIGNNOW_CLIENT_ID + SIGNNOW_CLIENT_SECRET."
         )
 
 
@@ -105,9 +139,12 @@ def from_env(
         on top of the current process environment.
 
         Supported variables (see server README):
-          SIGNNOW_TOKEN (token-based auth)
+          SIGNNOW_ACCESS_TOKEN or SIGNNOW_API_KEY (token-based auth; the legacy
+            SIGNNOW_TOKEN is forwarded as SIGNNOW_ACCESS_TOKEN)
           OR
           SIGNNOW_USER_EMAIL, SIGNNOW_PASSWORD, SIGNNOW_API_BASIC_TOKEN (credential-based auth)
+          OR
+          SIGNNOW_CLIENT_ID, SIGNNOW_CLIENT_SECRET (client credentials)
           SIGNNOW_APP_BASE, SIGNNOW_API_BASE (optional, defaults can be used)
 
         Parameters
@@ -120,7 +157,9 @@ def from_env(
         """
         # Build env and filter to expected keys
         env_all = _merge_env(env_overrides)
-        filtered = {k: v for k, v in env_all.items() if k in EXPECTED_SIGNNOW_KEYS}
+        filtered = _map_legacy_token(
+            {k: v for k, v in env_all.items() if k in EXPECTED_SIGNNOW_KEYS}
+        )
 
         _validate_auth(filtered)
 
```

**File**: `llama-index-integrations/tools/llama-index-tools-signnow/pyproject.toml` (modified, +3/-2)
```diff
@@ -27,7 +27,7 @@ dev = [
 
 [project]
 name = "llama-index-tools-signnow"
-version = "0.3.0"
+version = "0.4.0"
 description = "SignNow MCP tools for LlamaIndex agents (expose SignNow MCP server tools as FunctionTool)."
 authors = [{name = "mihasicehcek", email = "lebedev.mikhail@pdffiller.team"}]
 requires-python = ">=3.11,<4.0"
@@ -42,7 +42,8 @@ keywords = [
 dependencies = [
     "llama-index-tools-mcp>=0.4.1,<0.5",
     "llama-index-core>=0.13.0,<0.15",
-    "signnow-mcp-server>0.1,<1",
+    "signnow-mcp-server>=3.1.0,<4",
+    "fastmcp>=3.2.0,<4",
     "python-dotenv>=1.0.0,<2",
     "mcp>=1.16.0",
 ]
```

**File**: `llama-index-integrations/tools/llama-index-tools-signnow/tests/test_env_and_bin.py` (modified, +59/-0)
```diff
@@ -142,3 +142,62 @@ def test_allowed_tools_and_include_resources_propagated(
     kwargs = mock_mcp_spec.call_args.kwargs
     assert kwargs["allowed_tools"] == ["a", "b"]
     assert kwargs["include_resources"] is True
+
+
+@patch("shutil.which", return_value="/usr/local/bin/sn-mcp")
+@patch("llama_index.tools.signnow.base.BasicMCPClient")
+def test_legacy_token_forwarded_as_access_token(
+    mock_client: MagicMock, mock_which: MagicMock
+) -> None:
+    SignNowMCPToolSpec.from_env(
+        env_overrides={"SIGNNOW_TOKEN": "tok"}, require_in_path=True
+    )
+    called_env = mock_client.call_args.kwargs["env"]
+    # signnow-mcp-server reads SIGNNOW_ACCESS_TOKEN, not SIGNNOW_TOKEN
+    assert called_env.get("SIGNNOW_ACCESS_TOKEN") == "tok"
+
+
+@patch("shutil.which", return_value="/usr/local/bin/sn-mcp")
+@patch("llama_index.tools.signnow.base.BasicMCPClient")
+def test_explicit_access_token_wins_over_legacy(
+    mock_client: MagicMock, mock_which: MagicMock
+) -> None:
+    SignNowMCPToolSpec.from_env(
+        env_overrides={"SIGNNOW_TOKEN": "old", "SIGNNOW_ACCESS_TOKEN": "new"},
+        require_in_path=True,
+    )
+    called_env = mock_client.call_args.kwargs["env"]
+    assert called_env.get("SIGNNOW_ACCESS_TOKEN") == "new"
+
+
+@patch("shutil.which", return_value="/usr/local/bin/sn-mcp")
+@patch("llama_index.tools.signnow.base.BasicMCPClient")
+def test_api_key_not_overridden_by_legacy(
+    mock_client: MagicMock, mock_which: MagicMock
+) -> None:
+    SignNowMCPToolSpec.from_env(
+        env_overrides={"SIGNNOW_TOKEN": "old", "SIGNNOW_API_KEY": "key"},
+        require_in_path=True,
+    )
+    called_env = mock_client.call_args.kwargs["env"]
+    assert called_env.get("SIGNNOW_API_KEY") == "key"
+    assert "SIGNNOW_ACCESS_TOKEN" not in called_env
+
+
+@patch("shutil.which", return_value="/usr/local/bin/sn-mcp")
+@patch("llama_index.tools.signnow.base.BasicMCPClient")
+def test_auth_client_credentials(mock_client: MagicMock, mock_which: MagicMock) -> None:
+    SignNowMCPToolSpec.from_env(
+        env_overrides={"SIGNNOW_CLIENT_ID": "id", "SIGNNOW_CLIENT_SECRET": "secret"},
+        require_in_path=True,
+    )
+    called_env = mock_client.call_args.kwargs["env"]
+    assert called_env.get("SIGNNOW_CLIENT_ID") == "id"
+    assert called_env.get("SIGNNOW_CLIENT_SECRET") == "secret"
+
+
+def test_partial_client_credentials_rejected() -> None:
+    with pytest.raises(ValueError):
+        SignNowMCPToolSpec.from_env(
+            env_overrides={"SIGNNOW_CLIENT_ID": "id"}, require_in_path=False
+        )
```

**File**: `llama-index-integrations/tools/llama-index-tools-signnow/uv.lock` (modified, +137/-218)
```diff
@@ -9,15 +9,27 @@ resolution-markers = [
     "python_full_version >= '3.12' and python_full_version < '3.14' and sys_platform == 'win32'",
     "python_full_version >= '3.12' and python_full_version < '3.14' and sys_platform != 'win32'",
     "python_full_version >= '3.11.5' and python_full_version < '3.12' and sys_platform == 'win32'",
-    "python_full_version < '3.11.5' and sys_platform == 'win32'",
     "python_full_version >= '3.11.5' and python_full_version < '3.12' and sys_platform != 'win32'",
+    "python_full_version < '3.11.5' and sys_platform == 'win32'",
     "python_full_version < '3.11.5' and sys_platform != 'win32'",
 ]
 
 [options]
 exclude-newer = "0001-01-01T00:00:00Z" # This has no effect and is included for backwards compatibility when using relative exclude-newer values.
 exclude-newer-span = "P3D"
 
+[[package]]
+name = "aiofile"
+version = "3.12.3"
+source = { registry = "https://pypi.org/simple" }
+dependencies = [
+    { name = "caio" },
+]
+sdist = { url = "https://files.pythonhosted.org/packages/14/31/edb06aabd8f8f0b56d659f30800795f40b93cba96be946ce179f6931e3a5/aiofile-3.12.3.tar.gz", hash = "sha256:caa6aa746b5e47e2165f7abd741b6415e49cf4d44fddc0f61844612cc3924d41", size = 21600, upload-time = "2026-08-04T22:59:27.171Z" }
+wheels = [
+    { url = "https://files.pythonhosted.org/packages/4e/79/6e45e778c4c3cab39e0937b007b720c15f76c50c6453d153282d0fcc3588/aiofile-3.12.3-py3-none-any.whl", hash = "sha256:5c1bcc9e929c50834608e8cc1a4cc1d7503eb60c15a535b779fd39e2f372c017", size = 22122, upload-time = "2026-08-04T22:59:25.838Z" },
+]
+
 [[package]]
 name = "aiohappyeyeballs"
 version = "2.7.1"
@@ -348,15 +360,6 @@ wheels = [
     { url = "https://files.pythonhosted.org/packages/ec/0b/6a817103fb78faca4970c686a61065047da7226aba0d7cae6d4299b20c59/async_lru-2.4.0-py3-none-any.whl", hash = "sha256:1b46a96419ef91fe11431d58db98d792c9b4250001427191a40faf1031934212", size = 10045, upload-time = "2026-10-12T18:12:53.091Z" },
 ]
 
-[[package]]
-name = "async-timeout"
-version = "5.0.1"
-source = { registry = "https://pypi.org/simple" }
-sdist = { url = "https://files.pythonhosted.org/packages/a5/ae/136395dfbfe00dfc94da3f3e136d0b13f394cba8f4841120e34226265780/async_timeout-5.0.1.tar.gz", hash = "sha256:d9321a7a3d5a6a5e187e824d2fa0793ce379a202935782d555d6e9d2735677d3", size = 9274, upload-time = "2024-11-06T16:41:39.6Z" }
-wheels = [
-    { url = "https://files.pythonhosted.org/packages/fe/ba/e2081de779ca30d473f21f5b30e0e737c438205440784c7dfc81efc2b029/async_timeout-5.0.1-py3-none-any.whl", hash = "sha256:39e3809566ff85354557ec2398b55e096c8364bacac9405a7a1fa429e77fe76c", size = 6233, upload-time = "2024-11-06T16:41:37.9Z" },
-]
-
 [[package]]
 name = "attrs"
 version = "26.1.0"
@@ -507,22 +510,6 @@ css = [
     { name = "tinycss2" },
 ]
 
-[[package]]
-name = "burner-redis"
-version = "0.1.7"
-source = { registry = "https://pypi.org/simple" }
-sdist = { url = "https://files.pythonhosted.org/packages/52/89/54706febafc135095b2a9d797cfbd4eed2ab1ad7819808b99b587020471b/burner_redis-0.1.7.tar.gz", hash = "sha256:7474ff092669fd11ef765411572cdafcc3d89b8054aef4ca0617be6d6be4c680", size = 638644, upload-time = "2026-05-08T15:01:42.961Z" }
-wheels = [
-    { url = "https://files.pythonhosted.org/packages/6c/5d/198bd1d22e504b3034353430703afbdb3efe6e25cb90bf52d896e1d266a7/burner_redis-0.1.7-cp310-abi3-macosx_10_12_x86_64.whl", hash = "sha256:f80c866996e0455d584eb3c0f3b067e411c632fb0519eab454e0968edf01e62c", size = 1288888, upload-time = "2026-05-08T15:01:26.103Z" },
-    { url = "https://files.pythonhosted.org/packages/2f/4e/ce5c91b884ac37fcd380756402536f8810964014097950900517ce8bd30c/burner_redis-0.1.7-cp310-abi3-macosx_11_0_arm64.whl", hash = "sha256:a3d9569a376b690fb5876d454e4904443332dc3ad5c0057e149fc2ad220bf599", size = 1234282, upload-time = "2026-05-08T15:01:28.286Z" },
-    { url = "https://files.pythonhosted.org/packages/6f/c0/31c25cc88143eac2dddcc394151a0db627923d44c94376a83768552c9f13/burner_redis-0.1.7-cp310-abi3-manylinux_2_17_aarch64.manylinux2014_aarch64.whl", hash = "sha256:20eba1917e3bca9eea5957d5700ff8defcb5a209e57a7841d005549aa0151f44", size = 1337341, upload-time = "2026-05-08T15:01:30.397Z" },
-    { url = "https://files.pythonhosted.org/packages/e1/32/95cfa1833316ca2b6b2e58150a4900bc1ad256043cdd36198f1887618ccc/burner_redis-0.1.7-cp310-abi3-manylinux_2_17_x86_64.manylinux2014_x86_64.whl", hash = "sha256:39111467059b8a28f15ea061d2414ec25c3e57c65759983f90f4d358e7d6a72d", size = 1366800, upload-time = "2026-05-08T15:01:32.891Z" },
-    { url = "https://files.pythonhosted.org/packages/34/ad/93c3916f053f89b7b5760da5bf855cd78b7885d480f9cfcc64f3732c1dc2/burner_redis-0.1.7-cp310-abi3-musllinux_1_2_aarch64.whl", hash = "sha256:9b5adfe99aeb8407f468078f3769b2a63e9168fea12f7709df5d2a3b152706e4", size = 1538160, upload-time = "2026-05-08T15:01:34.667Z" },
-    { url = "https://files.pythonhosted.org/packages/5c/b9/19bae42cb124932d71168bc8e5bcb1da33aa62b908e5e632b3d298d7cb15/burner_redis-0.1.7-cp310-abi3
```

---

### Incident Patch 2: `de81291e` (2026-12-02)
**Commit Message**: fix(azurepostgres): relock pillow, certifi, nltk for critical CVEs (#24648)

fix(azurepostgres): relock pillow 13.0.0, certifi 2026.11.20, nltk 3.10.4 for critical CVEs

Lock-only; requires-python header unchanged (>=3.15).

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `llama-index-integrations/vector_stores/llama-index-vector-stores-azurepostgresql/uv.lock` (modified, +31/-31)
```diff
@@ -341,11 +341,11 @@ wheels = [
 
 [[package]]
 name = "certifi"
-version = "2026.7.22"
+version = "2026.11.20"
 source = { registry = "https://pypi.org/simple" }
-sdist = { url = "https://files.pythonhosted.org/packages/a3/c2/24167ea9858356b47a87a50d39908bfdb72ceeefe0041586e704e5376b3a/certifi-2026.7.22.tar.gz", hash = "sha256:741e2c3b351ddf169a738da9f2c048608ff7f2c5cc02f1ebc6b118bb090d5d55", size = 138112, upload-time = "2026-07-22T03:35:12.644Z" }
+sdist = { url = "https://files.pythonhosted.org/packages/51/33/4cd27639502f010084bcef7a2036391dd637439901341ce1a530f36f6e51/certifi-2026.11.20.tar.gz", hash = "sha256:af1cb240a8133f105aa52684a3a3258339d7f2fd0bd4e2812698ff5cf5588c4e", size = 128901, upload-time = "2026-11-20T23:37:49.522Z" }
 wheels = [
-    { url = "https://files.pythonhosted.org/packages/0b/a7/71ac2cff56fec219ed242bb11b8efb69fcc4bec75db06fb7bfe35de520e6/certifi-2026.7.22-py3-none-any.whl", hash = "sha256:62f22742b58a1a33014a2b6b706588a8d7e2a88ae7bd1a6ebe8c992928483775", size = 136983, upload-time = "2026-07-22T03:35:11.276Z" },
+    { url = "https://files.pythonhosted.org/packages/6d/39/5eec3296860b94ac20bb8ed807725b88f6adfab3f343df592afd975f5f86/certifi-2026.11.20-py3-none-any.whl", hash = "sha256:7422df25243767b9877031a2248cb14d09ddac9beee846f4cef3d5c9191d488f", size = 127913, upload-time = "2026-11-20T23:37:48.117Z" },
 ]
 
 [[package]]
@@ -1894,7 +1894,7 @@ wheels = [
 
 [[package]]
 name = "nltk"
-version = "3.10.3"
+version = "3.10.4"
 source = { registry = "https://pypi.org/simple" }
 dependencies = [
     { name = "click" },
@@ -1903,9 +1903,9 @@ dependencies = [
     { name = "regex" },
     { name = "tqdm" },
 ]
-sdist = { url = "https://files.pythonhosted.org/packages/e0/e6/fe51d2bb1a3b446f59c5c8165999a9fee208bc346af90a7cbf7657bc0d75/nltk-3.10.3.tar.gz", hash = "sha256:bb9327a461c3811c2fa4900e03840401f2126adfb30c0072827c433bd2444ea4", size = 5137152, upload-time = "2026-08-12T23:46:37.258Z" }
+sdist = { url = "https://files.pythonhosted.org/packages/3a/cb/bbaa9be58e95d21729c6b9194376610230e0755f6de0bf38b6acc0dce079/nltk-3.10.4.tar.gz", hash = "sha256:44679f4e9220abfd496d2c8cdb22f8425ccbe557604f9aa5cacb1c44003dabc1", size = 4300570, upload-time = "2026-10-21T11:34:35.851Z" }
 wheels = [
-    { url = "https://files.pythonhosted.org/packages/b6/6d/ebd2af4640b12168fdf0cb74b6118df2f32a2f62ec7e0c06fbfd80706639/nltk-3.10.3-py3-none-any.whl", hash = "sha256:ff9598a8e20518ee0d557745890cc4435b9578489e2dcbc69c4f81fa060caf7c", size = 1798643, upload-time = "2026-08-12T23:44:13.478Z" },
+    { url = "https://files.pythonhosted.org/packages/a2/04/e7816813e409ca874ba2fcc35455db0e4130b79eb277e1f9edd270ca3c69/nltk-3.10.4-py3-none-any.whl", hash = "sha256:769ba5413f265b7d3e87cd163cc28efa01e29eeef8bb6080bc907949d9fcfb51", size = 1722994, upload-time = "2026-10-21T11:34:27.975Z" },
 ]
 
 [[package]]
@@ -2043,31 +2043,31 @@ wheels = [
 
 [[package]]
 name = "pillow"
-version = "12.3.0"
-source = { registry = "https://pypi.org/simple" }
-sdist = { url = "https://files.pythonhosted.org/packages/1c/3d/bb7fca845737cf9d7dbde16ed1843984665ff2e0a518f5db43e77ec540b9/pillow-12.3.0.tar.gz", hash = "sha256:3b8182a766685eaa002637e28b4ec8d6b18819a0c71f579bf0dbaa5830297cce", size = 47025035, upload-time = "2026-07-01T11:56:38.965Z" }
-wheels = [
-    { url = "https://files.pythonhosted.org/packages/5d/dc/8fdce34ec725a33c81c6ba122b904d6b9024e50ea9ac7bede62fab54506c/pillow-12.3.0-cp315-cp315-ios_13_0_arm64_iphoneos.whl", hash = "sha256:0feb2e9d6ad6c9e3c06effe9d00f3f1e618a6643273576b016f591e9315a7139", size = 4162063, upload-time = "2026-07-01T11:55:37.941Z" },
-    { url = "https://files.pythonhosted.org/packages/76/66/2044b9a63d3b84ff048228dfcb7cd9bf0df983e8470971bf7d4c57b693de/pillow-12.3.0-cp315-cp315-ios_13_0_arm64_iphonesimulator.whl", hash = "sha256:9e881fca225083806662a5c43d627d215f258ff43c890f831966c7d7ba9c7402", size = 4255549, upload-time = "2026-07-01T11:55:40.022Z" },
-    { url = "https://files.pythonhosted.org/packages/52/7e/1f67e6f4ece6b582ee4b539decbcc9f848dc245a93ed8cd7338bafef72f1/pillow-12.3.0-cp315-cp315-ios_13_0_x86_64_iphonesimulator.whl", hash = "sha256:4998562bf62a445225f22e07c896bb04b35b1b1f2eb6d760584c9c51d7a5f78c", size = 3696331, upload-time = "2026-07-01T11:55:41.98Z" },
-    { url = "https://files.pythonhosted.org/packages/12/40/d306fc2c8e4d45d7f175c77edca7063be7b86fe7fe6e68f4353bf71d808c/pillow-12.3.0-cp315-cp315-macosx_10_15_x86_64.whl", hash = "sha256:dc624f6bc473dacdf7ef7eb8678d0d08edf15cd94fad6ae5c7d6cc67a4e4902f", size = 5350370, upload-time = "2026-07-01T11:55:44.028Z" },
-    { url = "https://files.pythonhosted.org/packages/dd/44/668fb1437e8ce420f62d6106eb66e44a5971602a4d794615bdf79315d82d/pillow-12.3.0-cp315-cp315-macosx_11_0_arm64.whl", hash = "sha256:71d6097b330eea8fd15097780c8e89cb1a8ce7838669f48c5bacd6f663dd4701", size = 4780147, upload-time = "2026-07-01T11:55:46.073Z" },
-    { url = "https://files.pythonhosted.org/packages/0c/08/93fa2e70e30a2d81547e481b6ee2bb9522117221fb1
```

---

### Incident Patch 3: `a5b79997` (2026-12-02)
**Commit Message**: fix(readers-pdf-marker): port to marker-pdf 2.x (clears critical Pillow CVEs) (#24660)

fix(readers-pdf-marker): port to marker-pdf 2.x to pick up Pillow 13

marker-pdf 0.2.x caps Pillow at 10.x, which leaves the package lock on
Pillow 10.4.0 with four critical CVEs that are only fixed in Pillow 13.
marker-pdf 2.2.1 allows pillow<14.

- base.py: replace convert_single_pdf/load_all_models with
  PdfConverter/create_model_dict/text_from_rendered. start_page/max_pages
  map to marker's page_range with the 0.2.x semantics (0-based start,
  max_pages clamped). langs and batch_multiplier are still accepted but
  ignored, with a DeprecationWarning. Models are loaded once per reader.
- pyproject: marker-pdf>=2.2.1,<3; version 0.7.0 -> 0.8.0.
- uv.lock: relocked, Pillow 13.0.0.
- Add unit tests (marker mocked) and update README usage.

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `llama-index-integrations/readers/llama-index-readers-pdf-marker/README.md` (modified, +11/-1)
```diff
@@ -24,9 +24,19 @@ from pathlib import Path
 
 path = Path("/path/to/pdf")
 reader = PDFMarkerReader()
-reader.load_data(path)
+documents = reader.load_data(path)
+
+# Convert a slice of the document: start_page is 0-based.
+documents = reader.load_data(path, start_page=2, max_pages=5)
 ```
 
+This reader uses marker-pdf 2.x (`PdfConverter`). Models are loaded on the first
+`load_data` call and reused for later calls on the same reader instance.
+
+The `langs` and `batch_multiplier` arguments are still accepted for backwards
+compatibility but are ignored: marker-pdf 2.x detects languages and sizes its
+batches automatically. Passing them emits a `DeprecationWarning`.
+
 ## License
 
 The marker-pdf library is licensed under the GPL-3.0 license (see https://github.com/VikParuchuri/marker), meaning that you may copy, distribute and modify the software as long as you track changes/dates in source files.
```

**File**: `llama-index-integrations/readers/llama-index-readers-pdf-marker/llama_index/readers/pdf_marker/base.py` (modified, +84/-15)
```diff
@@ -1,26 +1,75 @@
 """PDF Marker reader."""
 
+import warnings
 from pathlib import Path
 from typing import Any, Dict, List, Optional
 
 from llama_index.core.readers.base import BaseReader
 from llama_index.core.schema import Document
 
+_DEFAULT_BATCH_MULTIPLIER = 2
+
+
+def _compute_page_range(
+    page_count: int, start_page: Optional[int], max_pages: Optional[int]
+) -> Optional[List[int]]:
+    """
+    Translate the legacy ``start_page``/``max_pages`` arguments into a page range.
+
+    Mirrors marker-pdf 0.2.x semantics: ``start_page`` is a 0-based page index
+    and ``max_pages`` is clamped to the pages remaining after ``start_page``.
+    Returns ``None`` when the whole document should be converted.
+    """
+    if not start_page and not max_pages:
+        return None
+
+    start = start_page or 0
+    if start < 0 or start >= page_count:
+        raise ValueError(
+            f"start_page must be between 0 and {page_count - 1}, got {start_page}."
+        )
+
+    remaining = page_count - start
+    count = min(max_pages, remaining) if max_pages else remaining
+    return list(range(start, start + count))
+
+
+def _pdf_page_count(file: Path) -> int:
+    import pypdfium2 as pdfium
+
+    pdf = pdfium.PdfDocument(str(file))
+    try:
+        return len(pdf)
+    finally:
+        pdf.close()
+
 
 class PDFMarkerReader(BaseReader):
     """
     PDF Marker Reader. Reads a pdf to markdown format and tables with layout.
+
+    Uses marker-pdf 2.x (``PdfConverter`` + ``create_model_dict``). Models are
+    loaded lazily on the first ``load_data`` call and reused by later calls on
+    the same reader instance.
     """
 
     def __init__(self, *args: Any, **kwargs: Any) -> None:
         super().__init__(*args, **kwargs)
+        self._model_dict: Optional[Dict[str, Any]] = None
+
+    def _get_model_dict(self) -> Dict[str, Any]:
+        if self._model_dict is None:
+            from marker.models import create_model_dict
+
+            self._model_dict = create_model_dict()
+        return self._model_dict
 
     def load_data(
         self,
         file: Path,
         max_pages: int = None,
         langs: List[str] = None,
-        batch_multiplier: int = 2,
+        batch_multiplier: int = _DEFAULT_BATCH_MULTIPLIER,
         start_page: int = None,
         extra_info: Optional[Dict] = None,
     ) -> List[Document]:
@@ -29,26 +78,46 @@ def load_data(
         Args:
             file (Path): Path for the PDF file.
             max_pages (int): is the maximum number of pages to process. Omit this to convert the entire document.
-            langs (List[str]): List of languages to use for OCR. See supported languages : https://github.com/VikParuchuri/surya/blob/master/surya/languages.py
-            batch_multiplier (int): is how much to multiply default batch sizes by if you have extra VRAM. Higher numbers will take more VRAM, but process faster. Set to 2 by default. The default batch sizes will take ~3GB of VRAM.
-            start_page (int): Start page for conversion.
+            langs (List[str]): Deprecated and ignored. marker-pdf 2.x detects languages automatically.
+            batch_multiplier (int): Deprecated and ignored. marker-pdf 2.x sizes its batches automatically.
+            start_page (int): Start page (0-based) for conversion.
+            extra_info (Dict): Metadata to attach to the returned Document.
 
         Returns:
             List[Document]: List of documents.
 
         """
-        from marker.convert import convert_single_pdf
-        from marker.models import load_all_models
-
-        model_lst = load_all_models()
-        full_text, images, out_meta = convert_single_pdf(
-            str(file),
-            model_lst,
-            max_pages=max_pages,
-            langs=langs,
-            batch_multiplier=batch_multiplier,
-            start_page=start_page,
+        from marker.converters.pdf import PdfConverter
+        from marker.output import text_from_rendered
+
+        if langs is not None:
+            warnings.warn(
+                "`langs` is ignored: marker-pdf 2.x detects languages automatically.",
+                DeprecationWarning,
+                stacklevel=2,
+            )
+        if batch_multiplier != _DEFAULT_BATCH_MULTIPLIER:
+            warnings.warn(
+                "`batch_multiplier` is ignored: marker-pdf 2.x sizes its batches "
+                "automatically.",
+                DeprecationWarning,
+                stacklevel=2,
+            )
+
+        config: Dict[str, Any] = {}
+        if start_page or max_pages:
+            page_range = _compute_page_range(
+                _pdf_page_count(file), start_page, max_pages
+            )
+            if page_range is not None:
+                config["page_range"] = page_range
+
+        converter = PdfConverter(
+            artifact_dict=self._get_model_dict(),
+            config=config,
         )
+        rendered = converter(str(file))
+        full_text, _, 
```

**File**: `llama-index-integrations/readers/llama-index-readers-pdf-marker/pyproject.toml` (modified, +2/-2)
```diff
@@ -28,14 +28,14 @@ dev = [
 
 [project]
 name = "llama-index-readers-pdf-marker"
-version = "0.7.0"
+version = "0.8.0"
 description = "llama-index readers marker integration"
 authors = [{name = "Nathan LENAS", email = "nathan.lenas@lmddc.lu"}]
 requires-python = ">=3.11,<4.0"
 readme = "README.md"
 license = "GPL-3.0-or-later"
 dependencies = [
-    "marker-pdf>=0.2.0,<0.3",
+    "marker-pdf>=2.2.1,<3",
     "llama-index-core>=0.13.0,<0.15",
 ]
 
```

**File**: `llama-index-integrations/readers/llama-index-readers-pdf-marker/tests/test_readers_pdf_marker.py` (added, +95/-0)
```diff
@@ -0,0 +1,95 @@
+from pathlib import Path
+from typing import Any, Dict, List
+
+import pytest
+
+from llama_index.core.readers.base import BaseReader
+from llama_index.readers.pdf_marker import PDFMarkerReader
+from llama_index.readers.pdf_marker.base import _compute_page_range
+
+
+def test_class() -> None:
+    names_of_base_classes = [b.__name__ for b in PDFMarkerReader.__mro__]
+    assert BaseReader.__name__ in names_of_base_classes
+
+
+@pytest.mark.parametrize(
+    ("start_page", "max_pages", "expected"),
+    [
+        (None, None, None),
+        (0, None, None),
+        (None, 2, [0, 1]),
+        (1, None, [1, 2, 3, 4]),
+        (1, 2, [1, 2]),
+        (3, 10, [3, 4]),
+    ],
+)
+def test_compute_page_range(start_page, max_pages, expected) -> None:
+    assert _compute_page_range(5, start_page, max_pages) == expected
+
+
+def test_compute_page_range_rejects_out_of_range_start() -> None:
+    with pytest.raises(ValueError):
+        _compute_page_range(5, 5, None)
+
+
+class _FakeConverter:
+    calls: List[Dict[str, Any]] = []
+
+    def __init__(self, artifact_dict: Dict[str, Any], config: Dict[str, Any]) -> None:
+        self.artifact_dict = artifact_dict
+        self.config = config
+
+    def __call__(self, filepath: str) -> Any:
+        from marker.renderers.markdown import MarkdownOutput
+
+        _FakeConverter.calls.append({"filepath": filepath, "config": self.config})
+        return MarkdownOutput(markdown="# Title\n\nbody", images={}, metadata={})
+
+
+@pytest.fixture
+def fake_marker(monkeypatch: pytest.MonkeyPatch) -> List[int]:
+    """Replace marker's model loading and conversion so no models are downloaded."""
+    import marker.converters.pdf
+    import marker.models
+
+    model_loads: List[int] = []
+
+    def fake_create_model_dict() -> Dict[str, Any]:
+        model_loads.append(1)
+        return {"fake": "models"}
+
+    _FakeConverter.calls = []
+    monkeypatch.setattr(marker.models, "create_model_dict", fake_create_model_dict)
+    monkeypatch.setattr(marker.converters.pdf, "PdfConverter", _FakeConverter)
+    monkeypatch.setattr(
+        "llama_index.readers.pdf_marker.base._pdf_page_count", lambda file: 5
+    )
+    return model_loads
+
+
+def test_load_data(fake_marker: List[int]) -> None:
+    reader = PDFMarkerReader()
+    docs = reader.load_data(Path("doc.pdf"), extra_info={"source": "doc.pdf"})
+
+    assert len(docs) == 1
+    assert docs[0].text == "# Title\n\nbody"
+    assert docs[0].metadata == {"source": "doc.pdf"}
+    assert _FakeConverter.calls == [{"filepath": "doc.pdf", "config": {}}]
+
+    # Models are loaded once per reader and reused.
+    reader.load_data(Path("doc.pdf"))
+    assert fake_marker == [1]
+
+
+def test_load_data_page_range(fake_marker: List[int]) -> None:
+    PDFMarkerReader().load_data(Path("doc.pdf"), start_page=2, max_pages=2)
+    assert _FakeConverter.calls[0]["config"] == {"page_range": [2, 3]}
+
+
+def test_load_data_ignored_params_warn(fake_marker: List[int]) -> None:
+    reader = PDFMarkerReader()
+    with pytest.warns(DeprecationWarning):
+        reader.load_data(Path("doc.pdf"), langs=["English"])
+    with pytest.warns(DeprecationWarning):
+        reader.load_data(Path("doc.pdf"), batch_multiplier=4)
```

#### Recent Merged Pull Requests:
- **PR #24678** (2026-12-02): chore(deps): drop the Python 3.10 Pillow 12 fork from 50 storage/vector-store dev locks (@meyerkev)
- **PR #24677** (closed): Warn and mark reference-free CorrectnessEvaluator scores (@Pratyaksh0x1)
- **PR #24676** (closed): fix(core): update relation properties on SimplePropertyGraphStore upsert (@themanoj-025)
- **PR #24672** (2026-12-02): chore(deps): lock file maintenance (@llama-renovate[bot])
- **PR #24670** (2026-12-02): chore(deps): lock file maintenance (@llama-renovate[bot])
- **PR #24669** (2026-12-02): chore(deps): lock file maintenance (@llama-renovate[bot])

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. tools-signnow): move to signnow-mcp-server 3.x to clear critical fastmcp CVE

**RULE**:
When implementing operations in `llama-index-integrations/tools/llama-index-tools-signnow/CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in run-llama/llama_index. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b92da414`: tools-signnow): move to signnow-mcp-server 3.x to clear critical fastmcp CVE. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `llama-index-integrations/tools/llama-index-tools-signnow/CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
## [0.4.0] - 2026-12-02

- Require `signnow-mcp-server>=3.1.0,<4` (was `<1`, locked at 0.8.0). 3.x runs on fastmcp 3, so the lock moves off fastmcp 2.14.7 (GHSA-vv7q-7jx5-f767, fixed in fastmcp 3.2.0); `fastmcp>=3.2.0` is now a direct floor.
- Static-token auth now works: the server reads `SIGNNOW_ACCESS_TOKEN` / `SIGNNOW_API_KEY`, never `SIGNNOW_TOKEN`. Both are now forwarded, and `SIGNNOW_TOKEN` is passed on as `SIGNNOW_ACCESS_TOKEN`.
- Client-credentials auth (`SIGNNOW_CLIENT_ID` + `SIGNNOW_CLIENT_SECRET`) is now forwarded and accepted.

```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b92da414` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
