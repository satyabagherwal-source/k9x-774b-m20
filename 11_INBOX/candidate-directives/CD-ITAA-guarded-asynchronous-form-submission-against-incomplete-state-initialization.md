# Candidate Directive: [CD-ITAA] Guarded Asynchronous Form Submission Against Incomplete State Initialization

<!-- PROVENANCE_START
{
  "source_repository": "goharbor/harbor",
  "source_url": "https://github.com/goharbor/harbor",
  "source_version": "ece8c780",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T10:22:25.474Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-goharbor-harbor",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goharbor/harbor](https://github.com/goharbor/harbor) (Revision: `ece8c780`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T10:22:25.474Z`  
> **Learning ID**: `learn-github-goharbor-harbor`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
UI modal dialogs and asynchronous forms MUST NOT allow user submission while dependent domain collections (such as roles, permissions, or access control groups) are loading. Pre-selected default identifiers (e.g., `roleId = 1`) MUST be strictly validated against the currently loaded, active dataset before enabling submission buttons or dispatching payload network requests.

**WHY**:
When a component initializes state with a default role ID (`roleId: 1` = ProjectAdmin) and renders an empty or loading selection view, any premature form submission (via quick mouse click or Enter keypress) transmits the unvalidated default ID. In an enterprise access management system, this silently grants maximum privilege (e.g., Project Admin) to a newly added user or group, leading to critical privilege escalation.

**WHEN TO APPLY**:
Angular, React, Vue, or Web Component dialogs/forms binding models to asynchronously retrieved options where a default selection or model binding exists prior to network resolution.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Angular component pattern: Decoupling role selection and validating availability
import { Component, Input, OnInit } from '@angular/core';

export interface Role {
    id: number;
    name: string;
    is_builtin: boolean;
}

export interface RoleGroup {
    name: string;
    roles: Role[];
}

@Component({
    selector: 'app-add-member',
    template: `
        <form #currentForm="ngForm">
            <input type="text" [(ngModel)]="username" name="username" required />

            <!-- Isolated role picker sub-component with built-in loading/empty states -->
            <app-role-picker
                [roleGroups]="roleGroups"
                [(ngModel)]="roleId"
                name="member_role">
            </app-role-picker>

            <!-- Submit button remains strictly disabled if role is unavailable -->
            <button 
                type="button" 
                class="btn btn-primary"
                [disabled]="!isValid()" 
                (click)="onSubmit()">
                Add Member
            </button>
        </form>
    `
})
export class AddMemberComponent {
    @Input() roleGroups: RoleGroup[] | null = null;
    username: string = '';
    roleId: number | null = null;
    checkOnGoing: boolean = false;

    // Hard boundary: form is ONLY valid if roleId exists within loaded roleGroups
    isValid(): boolean {
        return (
            this.username.trim().length > 0 &&
            !this.checkOnGoing &&
            this.hasValidRoleSelection()
        );
    }

    private hasValidRoleSelection(): boolean {
        if (!this.roleGroups || this.roleGroups.length === 0 || this.roleId === null) {
            return false;
        }
        // Verify current roleId matches an existing, resolved role
        return this.roleGroups.some(group => 
            group.roles.some(r => r.id === this.roleId)
        );
    }

    onSubmit(): void {
        if (!this.isValid()) return;
        // Dispatch API request...
    }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Default model state with optimistic submission check
export class InsecureAddMemberComponent {
    roleId: number = 1; // HAZARD: Defaulting to 1 (ProjectAdmin)
    rolesLoaded: boolean = false;
    roles: any[] = [];

    // FLAW: If roles are still loading, currentForm.valid can return true,
    // sending roleId=1 without the user ever seeing or choosing the role!
    isFormValid(): boolean {
        return this.username !== '' && this.currentForm.valid;
    }
}
```

**VERIFICATION METHOD**:
Karma/Jasmine or Playwright test simulating delayed role arrival:
```typescript
it('must keep submission disabled when roles array is empty or loading', async () => {
    component.roleGroups = null; // Loading state
    component.username = 'alice';
    fixture.detectChanges();

    const submitBtn = fixture.nativeElement.querySelector('button.btn-primary');
    expect(submitBtn.disabled).toBeTrue();

    // Emulate loaded empty groups
    component.roleGroups = [];
    fixture.detectChanges();
    expect(submitBtn.disabled).toBeTrue();
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:22:25.474Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797243745474",
    "title": "Guarded Asynchronous Form Submission Against Incomplete State Initialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "goharbor/harbor",
    "source_uri": "https://github.com/goharbor/harbor",
    "source_version": "HEAD",
    "content_hash": "fd84475c63f100eabcef3979cd9f34c6ef3c5bf3cdc9e58a0996fb48bb95ac79"
  },
  "evidence_fingerprint": "94110ab92c61e587",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/2)",
        "Evidence-to-claim lexical alignment: 0%"
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-14T10:22:25.474Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "5d47665ed12354017dadc3504758875e2ca1901b65e306e9c0c753dd8a07f007"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
