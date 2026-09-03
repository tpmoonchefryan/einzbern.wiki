# TCRN Workflow documentation

[简体中文](Home) · English · [日本語](Home-ja) · [한국어](Home-ko) · [Français](Home-fr)

**A governance framework for AI Agent delivery. Every capability it claims is bound to a machine-falsifiable criterion.**

The repository front page says what this is, who it is for, and how to install it. This is where it says how to use it, what it is made of, and where it stops.

<table>
<tr>
<td align="center" width="25%">

### 24
P1 gates

</td>
<td align="center" width="25%">

### 122
criteria

</td>
<td align="center" width="25%">

### 61
guards

</td>
<td align="center" width="25%">

### 137
CLI verbs

</td>
</tr>
</table>

## Start here

| Page | What it covers |
| :--- | :--- |
| [Quick start](Quick-Start-en) | Install the toolchain, run the self-proof, create your first workspace |
| [Architecture](Architecture-en) | The five layers, and why the protocol layer is frozen |
| [Command reference](Command-Reference-en) | The 137 verbs by purpose, and how to list the authoritative catalog yourself |
| [Criteria and gates](Criteria-and-Gates-en) | What the 122 criteria, the 24 P1 gates and the nine acceptance groups each govern |
| [Repository layout](Repository-Layout-en) | What lives in each directory |
| [Known limits](Known-Limits-en) | Scale ceiling, single writer, recovery to the original path only |
| [FAQ](FAQ-en) | What it does not govern, and several boundaries that get misread |
| [Trust chain and releases](Trust-and-Releases-en) | How release bytes are verified, and what the helper does in that |

## Three things to know first

> [!IMPORTANT]
> **The capability list is whatever `commands` outputs, never what a document says.** Documentation can fall behind the code; the command catalog cannot. Reading a verb's name in a document and assuming its flags is the standard way to write a command that has never been valid.

> [!WARNING]
> **A gate being green or red is not advice.** Change what a criterion covers without re-proving it and the build fails. This is not a style preference; it is enforced.

> [!NOTE]
> **Push, tag and release are separate stops.** All local tests green does not mean it can go out.

## How this documentation is maintained

These pages are not gated — changing them turns no repository red. Every figure on them is therefore measured from source rather than carried forward. The commands that produce each figure are listed on the [Criteria and gates](Criteria-and-Gates-en) page.
