# Domain I — Content & Information Intelligence: Content & Information Intelligence: zulip-zulip-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zulip-zulip-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T21:32:56.835Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zulip-zulip-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zulip-zulip-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T21:32:56.835Z`  
> **Learning ID**: `LEARN-EVO-zulip-zulip-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zulip-zulip-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zulip-zulip-learnings.md`  
> **Source**: github ([https://github.com/zulip/zulip](https://github.com/zulip/zulip))  
> **Source Version**: `86e2311e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T19:52:11.323Z  
> **Learning ID**: `learn-github-zulip-zulip`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): zulip/zulip

> **Canonical Artifact**: `07_PROJECT_LEARNING/zulip-zulip-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/zulip/zulip](https://github.com/zulip/zulip))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T19:52:11.318Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zulip/zulip`
- **Description**: Zulip server and web application. Open-source team chat that helps teams stay productive and focused.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md
- **Stars / Engagement**: 26376 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `analytics/lib/time_utils.py`
```
from datetime import datetime, timedelta

from analytics.lib.counts import CountStat
from zerver.lib.timestamp import floor_to_day, floor_to_hour, verify_UTC


# If min_length is None, returns end_times from ceiling(start) to floor(end), inclusive.
# If min_length is greater than 0, pads the list to the left.
# So informally, time_range(Sep 20, Sep 22, day, None) returns [Sep 20, Sep 21, Sep 22],
# and time_range(Sep 20, Sep 22, day, 5) returns [Sep 18, Sep 19, Sep 20, Sep 21, Sep 22]
def time_range(
    start: datetime, end: datetime, frequency: str, min_length: int | None
) -> list[datetime]:
    verify_UTC(start)
    verify_UTC(end)
    if frequency == CountStat.HOUR:
        end = floor_to_hour(end)
        step = timedelta(hours=1)
    elif frequency == CountStat.DAY:
        end = floor_to_day(end)
        step = timedelta(days=1)
    else:
        raise AssertionError(f"Unknown frequency: {frequency}")

    times = []
    if min_length is not None:
        start = min(start, end - (min_length - 1) * step)
    current = end
    while current >= start:
        times.append(current)
        current -= step
    times.reverse()
    return times

```

### Core Architecture Module: `analytics/management/commands/check_analytics_state.py`
```
from dataclasses import dataclass
from datetime import timedelta
from typing import Any, Literal

from django.utils.timezone import now as timezone_now
from typing_extensions import override

from analytics.lib.counts import ALL_COUNT_STATS, CountStat
from analytics.models import installation_epoch
from scripts.lib.zulip_tools import atomic_nagios_write
from zerver.lib.management import ZulipBaseCommand
from zerver.lib.timestamp import TimeZoneNotUTCError, floor_to_day, floor_to_hour, verify_UTC
from zerver.models import Realm

states = {
    0: "OK",
    1: "WARNING",
    2: "CRITICAL",
    3: "UNKNOWN",
}


@dataclass
class NagiosResult:
    status: Literal["ok", "warning", "critical", "unknown"]
    message: str


class Command(ZulipBaseCommand):
    help = """Checks FillState table.

    Run as a cron job that runs every hour."""

    @override
    def handle(self, *args: Any, **options: Any) -> None:
        fill_state = self.get_fill_state()
        atomic_nagios_write("check-analytics-state", fill_state.status, fill_state.message)

    def get_fill_state(self) -> NagiosResult:
        if not Realm.objects.exists():
            return NagiosResult(status="ok", message="No realms exist, so not checking FillState.")

        warning_unfilled_properties = []
        critical_unfilled_properties = []
        for property, stat in ALL_COUNT_STATS.items():
            last_fill = stat.last_successful_fill()
            if last_fill is None:
                last_fill = installation_epoch()
            try:
                verify_UTC(last_fill)
            except TimeZoneNotUTCError:
                return NagiosResult(
                    status="critical", message=f"FillState not in UTC for {property}"
                )

            if stat.frequency == CountStat.DAY:
                floor_function = floor_to_day
                warning_threshold = timedelta(hours=26)
                critical_threshold = timedelta(hours=50)
            else:  # CountStat.HOUR
                floor_function = floor_to_hour
                warning_threshold = timedelta(minutes=90)
                critical_threshold = timedelta(minutes=150)

            if floor_function(last_fill) != last_fill:
                return NagiosResult(
                    status="critical",
                    message=f"FillState not on {stat.frequency} boundary for {property}",
                )

            time_to_last_fill = timezone_now() - last_fill
            if time_to_last_fill > critical_threshold:
                critical_unfilled_properties.append(property)
            elif time_to_last_fill > warning_threshold:
                warning_unfilled_properties.append(property)

        if len(critical_unfilled_properties) == 0 and len(warning_unfilled_properties) == 0:
            return NagiosResult(status="ok", message="FillState looks fine.")
        if len(critical_unfilled_properties) == 0:
            return NagiosResult(
                status="warning",
                message="Missed filling {} once.".format(
                    ", ".join(warning_unfilled_properties),
                ),
            )
        return NagiosResult(
            status="critical",
            message="Missed filling {} once. Missed filling {} at least twice.".format(
                ", ".join(warning_unfilled_properties),
                ", ".join(critical_unfilled_properties),
            ),
        )

```

### Core Architecture Module: `analytics/migrations/0001_squashed_0021_alter_fillstate_id.py`
```
# Generated by Django 5.0.7 on 2024-08-13 20:16

import django.db.models.deletion
from django.conf import settings
from django.db import migrations, models


class Migration(migrations.Migration):
    replaces = [
        ("analytics", "0001_initial"),
        ("analytics", "0002_remove_huddlecount"),
        ("analytics", "0003_fillstate"),
        ("analytics", "0004_add_subgroup"),
        ("analytics", "0005_alter_field_size"),
        ("analytics", "0006_add_subgroup_to_unique_constraints"),
        ("analytics", "0007_remove_interval"),
        ("analytics", "0008_add_count_indexes"),
        ("analytics", "0009_remove_messages_to_stream_stat"),
        ("analytics", "0010_clear_messages_sent_values"),
        ("analytics", "0011_clear_analytics_tables"),
        ("analytics", "0012_add_on_delete"),
        ("analytics", "0013_remove_anomaly"),
        ("analytics", "0014_remove_fillstate_last_modified"),
        ("analytics", "0015_clear_duplicate_counts"),
        ("analytics", "0016_unique_constraint_when_subgroup_null"),
        ("analytics", "0017_regenerate_partial_indexes"),
        ("analytics", "0018_remove_usercount_active_users_audit"),
        ("analytics", "0019_remove_unused_counts"),
        ("analytics", "0020_alter_installationcount_id_alter_realmcount_id_and_more"),
        ("analytics", "0021_alter_fillstate_id"),
    ]

    initial = True

    dependencies = [
        # Needed for foreign keys to core models like Realm.
        ("zerver", "0001_initial"),
        migrations.swappable_dependency(settings.AUTH_USER_MODEL),
    ]

    operations = [
        migrations.CreateModel(
            name="InstallationCount",
            fields=[
                (
                    "id",
                    models.BigAutoField(
                        auto_created=True, primary_key=True, serialize=False, verbose_name="ID"
                    ),
                ),
                ("property", models.CharField(max_length=32)),
                ("end_time", models.DateTimeField()),
                ("value", models.BigIntegerField()),
                ("subgroup", models.CharField(max_length=16, null=True)),
            ],
            options={
                "unique_together": set(),
                "constraints": [
                    models.UniqueConstraint(
                        condition=models.Q(("subgroup__isnull", False)),
                        fields=("property", "subgroup", "end_time"),
                        name="unique_installation_count",
                    ),
                    models.UniqueConstraint(
                        condition=models.Q(("subgroup__isnull", True)),
                        fields=("property", "end_time"),
                        name="unique_installation_count_null_subgroup",
                    ),
                ],
            },
        ),
        migrations.CreateModel(
            name="RealmCount",
            fields=[
                (
                    "id",
                    models.BigAutoField(
                        auto_created=True, primary_key=True, serialize=False, verbose_name="ID"
                    ),
                ),
                (
                    "realm",
                    models.ForeignKey(
                        on_delete=django.db.models.deletion.CASCADE, to="zerver.realm"
                    ),
                ),
                ("property", models.CharField(max_length=32)),
                ("end_time", models.DateTimeField()),
                ("value", models.BigIntegerField()),
                ("subgroup", models.CharField(max_length=16, null=True)),
            ],
            options={
                "indexes": [
                    models.Index(
                        fields=["property", "end_time"],
                        name="analytics_realmcount_property_end_time_3b60396b_idx",
                    )
                ],
                "unique_together": set(),
                "constraints": [
                    models.UniqueConstraint(
                        condition=models.Q(("subgroup__isnull", False)),
                        fields=("realm", "property", "subgroup", "end_time"),
                        name="unique_realm_count",
                    ),
                    models.UniqueConstraint(
                        condition=models.Q(("subgroup__isnull", True)),
                        fields=("realm", "property", "end_time"),
                        name="unique_realm_count_null_subgroup",
                    ),
                ],
            },
        ),
        migrations.CreateModel(
            name="StreamCount",
            fields=[
                (
                    "id",
                    models.BigAutoField(
                        auto_created=True, primary_key=True, serialize=False, verbose_name="ID"
                    ),
                ),
                (
                    "realm",
                    models.ForeignKey(
                        on_delete=django.db.models.deletion.CASCADE, to="zerver.realm"
                    ),
                ),
                (
                    "stream",
                    models.ForeignKey(
                        on_delete=django.db.models.deletion.CASCADE, to="zerver.stream"
                    ),
                ),
                ("property", models.CharField(max_length=32)),
                ("end_time", models.DateTimeField()),
                ("value", models.BigIntegerField()),
                ("subgroup", models.CharField(max_length=16, null=True)),
            ],
            options={
                "indexes": [
                    models.Index(
                        fields=["property", "realm", "end_time"],
                        name="analytics_streamcount_property_realm_id_end_time_155ae930_idx",
                    )
                ],
                "unique_together": set(),
                "constraints": [
                    models.UniqueConstraint(
                        condition=models.Q(("subgroup__isnull", False)),
                        fields=("stream", "property", "subgroup", "end_time"),
                        name="unique_stream_count",
                    ),
                    models.UniqueConstraint(
                        condition=models.Q(("subgroup__isnull", True)),
                        fields=("stream", "property", "end_time"),
                        name="unique_stream_count_null_subgroup",
                    ),
                ],
            },
        ),
        migrations.CreateModel(
            name="UserCount",
            fields=[
                (
                    "id",
                    models.BigAutoField(
                        auto_created=True, primary_key=True, serialize=False, verbose_name="ID"
                    ),
                ),
                (
                    "realm",
                    models.ForeignKey(
                        on_delete=django.db.models.deletion.CASCADE, to="zerver.realm"
                    ),
                ),
                (
                    "user",
                    models.ForeignKey(
                        on_delete=django.db.models.deletion.CASCADE, to=settings.AUTH_USER_MODEL
                    ),
                ),
                ("property", models.CharField(max_length=32)),
                ("end_time", models.DateTimeField()),
                ("value", models.BigIntegerField()),
                ("subgroup", models.CharField(max_length=16, null=True)),
            ],
            options={
                "indexes": [
                    models.Index(
                        fields=["property", "realm", "end_time"],
                        name="analytics_usercount_property_realm_id_end_time_591dbec1_idx",
                    )
                ],
                "unique_together": set(),
                "constraints": [
                    models.UniqueConstraint(
                        condition=models.Q(("subgroup__isnull", False)),
                        fields=("user", "property", "subgroup", "end_time"),
                        name="unique_user_count",
                    ),
                    models.UniqueConstraint(
                        condition=models.Q(("subgroup__isnull", True)),
                        fields=("user", "property", "end_time"),
                        name="unique_user_count_null_subgroup",
                    ),
                ],
            },
        ),
        migrations.CreateModel(
            name="FillState",
            fields=[
                (
                    "id",
                    models.BigAutoField(
                        auto_created=True, primary_key=True, serialize=False, verbose_name="ID"
                    ),
                ),
                ("property", models.CharField(max_length=40, unique=True)),
                ("end_time", models.DateTimeField()),
                ("state", models.PositiveSmallIntegerField()),
            ],
        ),
    ]

```

### Core Architecture Module: `analytics/migrations/0003_fillstate.py`
```
from django.db import migrations, models


class Migration(migrations.Migration):
    dependencies = [
        ("analytics", "0002_remove_huddlecount"),
    ]

    operations = [
        migrations.CreateModel(
            name="FillState",
            fields=[
                (
                    "id",
                    models.AutoField(
                        verbose_name="ID", serialize=False, auto_created=True, primary_key=True
                    ),
                ),
                ("property", models.CharField(unique=True, max_length=40)),
                ("end_time", models.DateTimeField()),
                ("state", models.PositiveSmallIntegerField()),
                ("last_modified", models.DateTimeField(auto_now=True)),
            ],
            bases=(models.Model,),
        ),
    ]

```

### Core Architecture Module: `analytics/migrations/0014_remove_fillstate_last_modified.py`
```
# Generated by Django 1.11.26 on 2020-01-27 04:32

from django.db import migrations


class Migration(migrations.Migration):
    dependencies = [
        ("analytics", "0013_remove_anomaly"),
    ]

    operations = [
        migrations.RemoveField(
            model_name="fillstate",
            name="last_modified",
        ),
    ]

```

### Core Architecture Module: `analytics/migrations/0021_alter_fillstate_id.py`
```
from django.db import migrations, models


class Migration(migrations.Migration):
    dependencies = [
        ("analytics", "0020_alter_installationcount_id_alter_realmcount_id_and_more"),
    ]

    operations = [
        migrations.AlterField(
            model_name="fillstate",
            name="id",
            field=models.BigAutoField(
                auto_created=True, primary_key=True, serialize=False, verbose_name="ID"
            ),
        ),
    ]

```

### Core Architecture Module: `corporate/lib/remote_billing_util.py`
```
import logging
from typing import Literal, TypedDict, overload

from django.http import HttpRequest
from django.utils.timezone import now as timezone_now
from django.utils.translation import gettext as _

from zerver.lib.exceptions import JsonableError, RemoteBillingAuthenticationError
from zerver.lib.timestamp import datetime_to_timestamp
from zilencer.models import (
    RemoteRealm,
    RemoteRealmBillingUser,
    RemoteServerBillingUser,
    RemoteZulipServer,
)

billing_logger = logging.getLogger("corporate.stripe")

# The sessions are relatively short-lived, so that we can avoid issues
# with users who have their privileges revoked on the remote server
# maintaining access to the billing page for too long.
REMOTE_BILLING_SESSION_VALIDITY_SECONDS = 2 * 60 * 60


class RemoteBillingUserDict(TypedDict):
    user_uuid: str
    user_email: str
    user_full_name: str


class RemoteBillingIdentityDict(TypedDict):
    user: RemoteBillingUserDict
    remote_server_uuid: str
    remote_realm_uuid: str

    remote_billing_user_id: int | None
    authenticated_at: int
    uri_scheme: Literal["http://", "https://"]

    next_page: str | None


class LegacyServerIdentityDict(TypedDict):
    # Currently this has only one field. We can extend this
    # to add more information as appropriate.
    remote_server_uuid: str

    remote_billing_user_id: int | None
    authenticated_at: int


class RemoteBillingIdentityExpiredError(Exception):
    def __init__(
        self,
        *,
        realm_uuid: str | None = None,
        server_uuid: str | None = None,
        uri_scheme: Literal["http://", "https://"] | None = None,
    ) -> None:
        self.realm_uuid = realm_uuid
        self.server_uuid = server_uuid
        self.uri_scheme = uri_scheme


@overload
def get_identity_dict_from_session(
    request: HttpRequest,
    *,
    realm_uuid: str | None,
    server_uuid: None,
) -> RemoteBillingIdentityDict | None: ...
@overload
def get_identity_dict_from_session(
    request: HttpRequest,
    *,
    realm_uuid: None,
    server_uuid: str | None,
) -> LegacyServerIdentityDict | None: ...
def get_identity_dict_from_session(
    request: HttpRequest,
    *,
    realm_uuid: str | None,
    server_uuid: str | None,
) -> RemoteBillingIdentityDict | LegacyServerIdentityDict | None:
    if not (realm_uuid or server_uuid):
        return None

    identity_dicts = request.session.get("remote_billing_identities")
    if identity_dicts is None:
        return None

    if realm_uuid is not None:
        result = identity_dicts.get(f"remote_realm:{realm_uuid}")
    else:
        assert server_uuid is not None
        result = identity_dicts.get(f"remote_server:{server_uuid}")

    if result is None:
        return None
    if (
        datetime_to_timestamp(timezone_now()) - result["authenticated_at"]
        > REMOTE_BILLING_SESSION_VALIDITY_SECONDS
    ):
        # In this case we raise, because callers want to catch this as an explicitly
        # different scenario from the user not being authenticated, to handle it nicely
        # by redirecting them to their login page.
        raise RemoteBillingIdentityExpiredError(
            realm_uuid=result.get("remote_realm_uuid"),
            server_uuid=result.get("remote_server_uuid"),
            uri_scheme=result.get("uri_scheme"),
        )

    return result


def get_remote_realm_and_user_from_session(
    request: HttpRequest,
    realm_uuid: str | None,
) -> tuple[RemoteRealm, RemoteRealmBillingUser]:
    identity_dict: RemoteBillingIdentityDict | None = get_identity_dict_from_session(
        request, realm_uuid=realm_uuid, server_uuid=None
    )

    if identity_dict is None:
        raise RemoteBillingAuthenticationError

    remote_server_uuid = identity_dict["remote_server_uuid"]
    remote_realm_uuid = identity_dict["remote_realm_uuid"]

    try:
        remote_realm = RemoteRealm.objects.get(
            uuid=remote_realm_uuid, server__uuid=remote_server_uuid
        )
    except RemoteRealm.DoesNotExist:
        raise AssertionError(
            "The remote realm is missing despite being in the RemoteBillingIdentityDict"
        )

    if (
        remote_realm.registration_deactivated
        or remote_realm.realm_deactivated
        or remote_realm.server.deactivated
    ):
        raise JsonableError(_("Registration is deactivated"))

    remote_billing_user_id = identity_dict["remote_billing_user_id"]
    # We only put IdentityDicts with remote_billing_user_id in the session in this flow,
    # because the RemoteRealmBillingUser already exists when this is inserted into the session
    # at the end of authentication.
    assert remote_billing_user_id is not None

    try:
        remote_billing_user = RemoteRealmBillingUser.objects.get(
            id=remote_billing_user_id, remote_realm=remote_realm
        )
    except RemoteRealmBillingUser.DoesNotExist:
        raise AssertionError

    return remote_realm, remote_billing_user


def get_remote_server_and_user_from_session(
    request: HttpRequest,
    server_uuid: str,
) -> tuple[RemoteZulipServer, RemoteServerBillingUser | None]:
    identity_dict: LegacyServerIdentityDict | None = get_identity_dict_from_session(
        request, realm_uuid=None, server_uuid=server_uuid
    )

    if identity_dict is None:
        raise RemoteBillingAuthenticationError

    remote_server_uuid = identity_dict["remote_server_uuid"]
    try:
        remote_server = RemoteZulipServer.objects.get(uuid=remote_server_uuid)
    except RemoteZulipServer.DoesNotExist:
        raise JsonableError(_("Invalid remote server."))

    if remote_server.deactivated:
        raise JsonableError(_("Registration is deactivated"))

    remote_billing_user_id = identity_dict.get("remote_billing_user_id")
    if remote_billing_user_id is None:
        return remote_server, None

    try:
        remote_billing_user = RemoteServerBillingUser.objects.get(
            id=remote_billing_user_id, remote_server=remote_server
        )
    except RemoteServerBillingUser.DoesNotExist:
        remote_billing_user = None

    return remote_server, remote_billing_user

```

### Core Architecture Module: `corporate/models/stripe_state.py`
```
from typing import Any, Union

from django.contrib.contenttypes.fields import GenericForeignKey
from django.contrib.contenttypes.models import ContentType
from django.db import models
from django.db.models import CASCADE, SET_NULL

from corporate.models.customers import Customer


class Event(models.Model):
    stripe_event_id = models.CharField(max_length=255)

    type = models.CharField(max_length=255)

    RECEIVED = 1
    EVENT_HANDLER_STARTED = 30
    EVENT_HANDLER_FAILED = 40
    EVENT_HANDLER_SUCCEEDED = 50
    status = models.SmallIntegerField(default=RECEIVED)

    content_type = models.ForeignKey(ContentType, on_delete=models.CASCADE)
    object_id = models.PositiveIntegerField(db_index=True)
    content_object = GenericForeignKey("content_type", "object_id")

    handler_error = models.JSONField(default=None, null=True)

    def get_event_handler_details_as_dict(self) -> dict[str, Any]:
        details_dict = {}
        details_dict["status"] = {
            Event.RECEIVED: "not_started",
            Event.EVENT_HANDLER_STARTED: "started",
            Event.EVENT_HANDLER_FAILED: "failed",
            Event.EVENT_HANDLER_SUCCEEDED: "succeeded",
        }[self.status]
        if self.handler_error:
            details_dict["error"] = self.handler_error
        return details_dict


def get_last_associated_event_by_type(
    content_object: Union["Invoice", "PaymentIntent", "Session"], event_type: str
) -> Event | None:
    content_type = ContentType.objects.get_for_model(type(content_object))
    return Event.objects.filter(
        content_type=content_type, object_id=content_object.id, type=event_type
    ).last()


class Session(models.Model):
    customer = models.ForeignKey(Customer, on_delete=CASCADE)
    stripe_session_id = models.CharField(max_length=255, unique=True)

    CARD_UPDATE_FROM_BILLING_PAGE = 40
    CARD_UPDATE_FROM_UPGRADE_PAGE = 50
    type = models.SmallIntegerField()

    CREATED = 1
    COMPLETED = 10
    status = models.SmallIntegerField(default=CREATED)

    # Did the user opt to manually manage licenses before clicking on update button?
    is_manual_license_management_upgrade_session = models.BooleanField(default=False)

    # CustomerPlan tier that the user is upgrading to.
    tier = models.SmallIntegerField(null=True)

    def get_status_as_string(self) -> str:
        return {Session.CREATED: "created", Session.COMPLETED: "completed"}[self.status]

    def get_type_as_string(self) -> str:
        return {
            Session.CARD_UPDATE_FROM_BILLING_PAGE: "card_update_from_billing_page",
            Session.CARD_UPDATE_FROM_UPGRADE_PAGE: "card_update_from_upgrade_page",
        }[self.type]

    def to_dict(self) -> dict[str, Any]:
        session_dict: dict[str, Any] = {}

        session_dict["status"] = self.get_status_as_string()
        session_dict["type"] = self.get_type_as_string()
        session_dict["is_manual_license_management_upgrade_session"] = (
            self.is_manual_license_management_upgrade_session
        )
        session_dict["tier"] = self.tier
        event = self.get_last_associated_event()
        if event is not None:
            session_dict["event_handler"] = event.get_event_handler_details_as_dict()
        return session_dict

    def get_last_associated_event(self) -> Event | None:
        if self.status == Session.CREATED:
            return None
        return get_last_associated_event_by_type(self, "checkout.session.completed")


class PaymentIntent(models.Model):  # nocoverage
    customer = models.ForeignKey(Customer, on_delete=CASCADE)
    stripe_payment_intent_id = models.CharField(max_length=255, unique=True)

    REQUIRES_PAYMENT_METHOD = 1
    REQUIRES_CONFIRMATION = 20
    REQUIRES_ACTION = 30
    PROCESSING = 40
    REQUIRES_CAPTURE = 50
    CANCELLED = 60
    SUCCEEDED = 70

    status = models.SmallIntegerField()
    last_payment_error = models.JSONField(default=None, null=True)

    @classmethod
    def get_status_integer_from_status_text(cls, status_text: str) -> int:
        return getattr(cls, status_text.upper())

    def get_status_as_string(self) -> str:
        return {
            PaymentIntent.REQUIRES_PAYMENT_METHOD: "requires_payment_method",
            PaymentIntent.REQUIRES_CONFIRMATION: "requires_confirmation",
            PaymentIntent.REQUIRES_ACTION: "requires_action",
            PaymentIntent.PROCESSING: "processing",
            PaymentIntent.REQUIRES_CAPTURE: "requires_capture",
            PaymentIntent.CANCELLED: "cancelled",
            PaymentIntent.SUCCEEDED: "succeeded",
        }[self.status]

    def get_last_associated_event(self) -> Event | None:
        if self.status == PaymentIntent.SUCCEEDED:
            event_type = "payment_intent.succeeded"
        # TODO: Add test for this case. Not sure how to trigger naturally.
        else:  # nocoverage
            return None  # nocoverage
        return get_last_associated_event_by_type(self, event_type)

    def to_dict(self) -> dict[str, Any]:
        payment_intent_dict: dict[str, Any] = {}
        payment_intent_dict["status"] = self.get_status_as_string()
        event = self.get_last_associated_event()
        if event is not None:
            payment_intent_dict["event_handler"] = event.get_event_handler_details_as_dict()
        return payment_intent_dict


class Invoice(models.Model):
    customer = models.ForeignKey(Customer, on_delete=CASCADE)
    stripe_invoice_id = models.CharField(max_length=255, unique=True)
    plan = models.ForeignKey("CustomerPlan", null=True, default=None, on_delete=SET_NULL)
    is_created_for_free_trial_upgrade = models.BooleanField(default=False)

    SENT = 1
    PAID = 2
    VOID = 3
    status = models.SmallIntegerField()

    def get_status_as_string(self) -> str:
        return {
            Invoice.SENT: "sent",
            Invoice.PAID: "paid",
            Invoice.VOID: "void",
        }[self.status]

    def get_last_associated_event(self) -> Event | None:
        if self.status == Invoice.PAID:
            event_type = "invoice.paid"
        elif self.status == Invoice.VOID:
            event_type = "invoice.voided"
        # A SENT invoice has no associated event yet.
        else:
            return None
        return get_last_associated_event_by_type(self, event_type)

    def to_dict(self) -> dict[str, Any]:
        stripe_invoice_dict: dict[str, Any] = {}
        stripe_invoice_dict["status"] = self.get_status_as_string()
        event = self.get_last_associated_event()
        if event is not None:
            stripe_invoice_dict["event_handler"] = event.get_event_handler_details_as_dict()
        return stripe_invoice_dict

```

### Core Architecture Module: `corporate/views/webhook.py`
```
import json
import logging

from django.conf import settings
from django.contrib.contenttypes.models import ContentType
from django.http import HttpRequest, HttpResponse
from django.views.decorators.csrf import csrf_exempt

from corporate.models.stripe_state import Event, Invoice, Session
from zproject.config import get_secret

billing_logger = logging.getLogger("corporate.stripe")


@csrf_exempt
def stripe_webhook(request: HttpRequest) -> HttpResponse:
    import stripe

    from corporate.lib.stripe import STRIPE_API_VERSION
    from corporate.lib.stripe_event_handler import (
        handle_checkout_session_completed_event,
        handle_invoice_paid_event,
        handle_invoice_voided_event,
    )

    stripe_webhook_endpoint_secret = get_secret("stripe_webhook_endpoint_secret", "")
    if (
        stripe_webhook_endpoint_secret and not settings.TEST_SUITE
    ):  # nocoverage: We can't verify the signature in test suite since we fetch the events
        # from Stripe events API and manually post to the webhook endpoint.
        stripe_signature = request.headers.get("Stripe-Signature")
        if stripe_signature is None:
            return HttpResponse(status=400)
        try:
            stripe_event = stripe.Webhook.construct_event(
                request.body,
                stripe_signature,
                stripe_webhook_endpoint_secret,
            )
        except ValueError:
            return HttpResponse(status=400)
        except stripe.SignatureVerificationError:
            return HttpResponse(status=400)
    else:
        assert not settings.PRODUCTION
        try:
            stripe_event = stripe.Event.construct_from(json.loads(request.body), stripe.api_key)
        except Exception:
            return HttpResponse(status=400)

    if stripe_event.api_version != STRIPE_API_VERSION:
        error_message = f"Mismatch between billing system Stripe API version({STRIPE_API_VERSION}) and Stripe webhook event API version({stripe_event.api_version})."
        billing_logger.error(error_message)
        return HttpResponse(status=400)

    if stripe_event.type not in [
        "checkout.session.completed",
        "invoice.paid",
        "invoice.voided",
    ]:
        return HttpResponse(status=200)

    if Event.objects.filter(stripe_event_id=stripe_event.id).exists():
        return HttpResponse(status=200)

    event = Event(stripe_event_id=stripe_event.id, type=stripe_event.type)

    if stripe_event.type == "checkout.session.completed":
        stripe_session = stripe_event.data.object
        assert isinstance(stripe_session, stripe.checkout.Session)
        try:
            session = Session.objects.get(stripe_session_id=stripe_session.id)
        except Session.DoesNotExist:
            return HttpResponse(status=200)
        event.content_type = ContentType.objects.get_for_model(Session)
        event.object_id = session.id
        event.save()
        handle_checkout_session_completed_event(stripe_session, event)
    elif stripe_event.type in ("invoice.paid", "invoice.voided"):
        stripe_invoice = stripe_event.data.object
        assert isinstance(stripe_invoice, stripe.Invoice)
        try:
            invoice = Invoice.objects.get(stripe_invoice_id=stripe_invoice.id)
        except Invoice.DoesNotExist:
            return HttpResponse(status=200)
        event.content_type = ContentType.objects.get_for_model(Invoice)
        event.object_id = invoice.id
        event.save()
        if stripe_event.type == "invoice.paid":
            handle_invoice_paid_event(stripe_invoice, event)
        else:
            handle_invoice_voided_event(stripe_invoice, event)
    # We don't need to process failed payments via webhooks since we directly charge users
    # when they click on "Purchase" button and immediately provide feedback for failed payments.
    # If the feedback is not immediate, our event_status handler checks for payment status and informs the user.
    return HttpResponse(status=200)

```

### Core Architecture Module: `scripts/lib/check_rabbitmq_queue.py`
```
import json
import os
import re
import subprocess
import sys
import time
from collections import defaultdict
from typing import Any

ZULIP_PATH = os.path.dirname(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

sys.path.append(ZULIP_PATH)
from scripts.lib.zulip_tools import atomic_nagios_write, get_config, get_config_file

normal_queues = [
    "deferred_work",
    "deferred_email_senders",
    "digest_emails",
    "email_mirror",
    "email_senders",
    "embed_links",
    "embedded_bots",
    "missedmessage_emails",
    "missedmessage_mobile_notifications",
    "outgoing_webhooks",
    "thumbnail",
    "user_activity",
    "user_activity_interval",
]

# These queues exist only when a server opts into them; until then their
# events stay in deferred_work, and there is no consumer to monitor.
if get_config(get_config_file(), "application_server", "dedicated_soft_reactivation_queue", False):
    normal_queues.append("soft_reactivation")

if get_config(
    get_config_file(), "application_server", "dedicated_deferred_work_high_latency_queue", False
):
    normal_queues.append("deferred_work_high_latency")

mobile_notification_shards = int(
    get_config(get_config_file(), "application_server", "mobile_notification_shards", "1")
)
user_activity_shards = int(
    get_config(get_config_file(), "application_server", "user_activity_shards", "1")
)

OK = 0
WARNING = 1
CRITICAL = 2
UNKNOWN = 3

states = {
    0: "OK",
    1: "WARNING",
    2: "CRITICAL",
    3: "UNKNOWN",
}

MAX_SECONDS_TO_CLEAR: defaultdict[str, int] = defaultdict(
    lambda: 30,
    deferred_work=600,
    # Soft reactivations are the deferred_work backfills split into their
    # own queue; keep deferred_work's generous clear-time budget so the slow
    # backfills that motivated the split don't trip false alerts.
    soft_reactivation=600,
    # Every job in this queue can take many minutes, so even a single job
    # in flight makes the estimated time to clear the backlog that long.
    deferred_work_high_latency=3 * 60 * 60,
    digest_emails=1200,
    missedmessage_mobile_notifications=120,
    embed_links=60,
    email_senders=90,
    deferred_email_senders=3600,
)
CRITICAL_SECONDS_TO_CLEAR: defaultdict[str, int] = defaultdict(
    lambda: 60,
    deferred_work=900,
    soft_reactivation=900,
    deferred_work_high_latency=6 * 60 * 60,
    missedmessage_mobile_notifications=180,
    digest_emails=1800,
    embed_links=90,
    email_senders=300,
    deferred_email_senders=4500,
)


def analyze_queue_stats(
    queue_name: str, stats: dict[str, Any], queue_count_rabbitmqctl: int
) -> dict[str, Any]:
    now = int(time.time())
    if stats == {}:
        return dict(status=UNKNOWN, name=queue_name, message="invalid or no stats data")

    if now - stats["update_time"] > 180 and queue_count_rabbitmqctl > 10:
        # Queue isn't updating the stats file and has some events in
        # the backlog, it's likely stuck.
        #
        # TODO: There's an unlikely race condition here - if the queue
        # was fully emptied and was idle due to no new events coming
        # for over 180 seconds, suddenly gets a burst of events and
        # this code runs exactly in the very small time window between
        # those events popping up and the queue beginning to process
        # the first one (which will refresh the stats file at the very
        # start), we'll incorrectly return the CRITICAL status. The
        # chance of that happening should be negligible because the queue
        # worker should wake up immediately and log statistics before
        # starting to process the first event.
        return dict(
            status=CRITICAL,
            name=queue_name,
            message="queue appears to be stuck, last update {}, queue size {}".format(
                stats["update_time"], queue_count_rabbitmqctl
            ),
        )

    current_size = queue_count_rabbitmqctl
    average_consume_time = stats["recent_average_consume_time"]
    if average_consume_time is None:
        # Queue just started; we can't effectively estimate anything.
        #
        # If the queue is stuck in this state and not processing
        # anything, eventually the `update_time` rule above will fire.
        return dict(status=OK, name=queue_name, message="")

    expected_time_to_clear_backlog = current_size * average_consume_time
    if expected_time_to_clear_backlog > MAX_SECONDS_TO_CLEAR[queue_name]:
        if expected_time_to_clear_backlog > CRITICAL_SECONDS_TO_CLEAR[queue_name]:
            status = CRITICAL
        else:
            status = WARNING

        return dict(
            status=status,
            name=queue_name,
            message=f"clearing the backlog will take too long: {expected_time_to_clear_backlog}s, size: {current_size}",
        )

    return dict(status=OK, name=queue_name, message="")


WARN_COUNT_THRESHOLD_DEFAULT = 10
CRITICAL_COUNT_THRESHOLD_DEFAULT = 50


def check_other_queues(queue_counts_dict: dict[str, int]) -> list[dict[str, Any]]:
    """Do a simple queue size check for queues whose workers don't publish stats files."""

    results = []
    for queue, count in queue_counts_dict.items():
        if queue in normal_queues:
            continue

        if count > CRITICAL_COUNT_THRESHOLD_DEFAULT:
            results.append(dict(status=CRITICAL, name=queue, message=f"count critical: {count}"))
        elif count > WARN_COUNT_THRESHOLD_DEFAULT:
            results.append(dict(status=WARNING, name=queue, message=f"count warning: {count}"))
        else:
            results.append(dict(status=OK, name=queue, message=""))

    return results


def check_rabbitmq_queues() -> None:
    pattern = re.compile(r"(\w+)\t(\d+)\t(\d+)")
    if "USER" in os.environ and os.environ["USER"] not in ["root", "rabbitmq"]:
        print("This script must be run as the root or rabbitmq user")

    list_queues_output = subprocess.check_output(
        ["/usr/sbin/rabbitmqctl", "list_queues", "name", "messages", "consumers"],
        text=True,
    )
    queue_counts_rabbitmqctl = {}
    queues_with_consumers = []
    for line in list_queues_output.split("\n"):
        line = line.strip()
        m = pattern.match(line)
        if m:
            queue = m.group(1)
            count = int(m.group(2))
            consumers = int(m.group(3))
            queue_counts_rabbitmqctl[queue] = count
            if consumers > 0 and not queue.startswith("notify_tornado"):
                queues_with_consumers.append(queue)

    queue_stats_dir = subprocess.check_output(
        [os.path.join(ZULIP_PATH, "scripts/get-django-setting"), "QUEUE_STATS_DIR"],
        text=True,
    ).strip()
    queue_stats: dict[str, dict[str, Any]] = {}

    check_queues = normal_queues
    if mobile_notification_shards > 1:
        # For sharded queue workers, where there's a separate queue
        # for each shard, we need to make sure none of those are
        # backlogged.
        check_queues += [
            f"missedmessage_mobile_notifications_shard{d}"
            for d in range(1, mobile_notification_shards + 1)
        ]
    if user_activity_shards > 1:
        check_queues += [f"user_activity_shard{d}" for d in range(1, user_activity_shards + 1)]

    queues_to_check = set(check_queues).intersection(set(queues_with_consumers))
    for queue in queues_to_check:
        fn = queue + ".stats"
        file_path = os.path.join(queue_stats_dir, fn)
        if not os.path.exists(file_path):
            queue_stats[queue] = {}
            continue

        with open(file_path) as f:
            try:
                queue_stats[queue] = json.load(f)
            except json.decoder.JSONDecodeError:
                queue_stats[queue] = {}

    results = []
    for queue_name, stats in queue_stats.items():
        results.append(analyze_queue_stats(queue_name, stats, queue_counts_rabbitmqctl[queue_name]))

    results.extend(check_other_queues(queue_counts_rabbitmqctl))

    status = max(result["status"] for result in results)

    if status > 0:
        queue_error_template = "queue {} problem: {}:{}"
        error_message = "; ".join(
            queue_error_template.format(result["name"], states[result["status"]], result["message"])
            for result in results
            if result["status"] > 0
        )
        sys.exit(
            atomic_nagios_write(
                "check-rabbitmq-results",
                "critical" if status == CRITICAL else "warning",
                error_message,
            )
        )
    else:
        atomic_nagios_write("check-rabbitmq-results", "ok", "queues normal")

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #40737** (2026-11-17): **Vagrant 2.4 on macOS fails with false forwarded port 9991 collision**
  *Symptoms*: ### Describe the bug When running `vagrant up --provider=docker` on macOS using modern Vagrant (v2.4.x, which embeds Ruby 3.3), provisioning fails immediately due to a false `ForwardPortCollision`:  ```text Vagrant cannot forward the specified ports on this VM, since they would collide with some other application that is already listening on these ports. The forwarded port to 9991 is already in use on the host machine. ```  No service or process is listening on port 9991 (verified via `lsof -nP -iTCP:9991`).  ### Environment - **Host OS**: macOS (Apple Silicon / Intel) - **Vagrant Version**: 2.4.9 (embedded Ruby 3.3.0) - **Provider**: Docker (Docker Desktop on macOS)  ### Steps to reproduce 1. Clone the Zulip repository on macOS. 2. Install Docker Desktop and Vagrant via Homebrew (`brew install hashicorp/tap/hashicorp-vagrant`). 3. Ensure no local service is listening on port 9991. 4. Run `vagrant up --provider=docker`. 5. Observe the false port collision failure on port 9991.  ### Root Cause Vagrant checks whether a port is open in `lib/vagrant/util/is_port_open.rb` by executing: ```ruby Socket.tcp(host, port, connect_timeout: 0.1).close ``` expecting an `Errno::ECONNREFUSED` exception if the port is closed.  On Darwin with Ruby 3.3, a non-blocking connect (`connect_timeout`) to an unused port does not raise `Errno::ECONNREFUSED`. Instead, `IO.select` marks the socket writable, and the error code is held in the socket option `SO_ERROR: 61 (ECONNREFUSED)`.   Because no except

- **Issue #40704** (2026-11-17): **Update 12.4 to 13.2**
  *Symptoms*: Following an update from 12.4 to 13.2, the following issues have appeared on Windows 7 clients using Firefox 115.26: 1. Status indicators have turned white. 2. The `message_feed_container` header overlaps with the main window.  <img width="1366" height="452" alt="zulip" src="https://github.com/user-attachments/assets/92a03a3e-31aa-4ca9-b3d4-937ff6b6c628" />  I also noticed that there are long-running requests leading up to these events:  <img width="1262" height="335" alt="events_1" src="https://github.com/user-attachments/assets/997b752a-28df-4ba3-a42b-3705af83a81d" /> 
  **Post-Mortem & Fix Analysis**:
  > A couple preliminary things to try on your end while I chat with folks here: - Are your users able to update to a more recent version of Firefox ESR 115? It looks like 115.45 was just released. - Can they try Zulip Desktop https://zulip.com/apps/?
  > Update: the oldest Firefox that we support in Zulip 13 is ESR 126. However, our team is not able to think of any changes between 12 and 13 that would cause the display issues you're seeing. Wondering if there could be something cached on the user's system that’s causing this?  Please feel welcome to come chat about it in the [production help](https://chat.zulip.org/#narrow/channel/31-production-help) channel of the [Zulip Development Community](https://zulip.com/development-community/)! Folks with more helpful context are active there.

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

### Incident Patch 1: `d116c7c6` (2026-05-06)
**Commit Message**: cache: Add read-through helper with stale-cache race protection.

The usual read-through pattern is cache_get, miss, fetch from the
database, and cache_set with the found value.  If a writer process
commits a change and deletes the key (to invalidate the cache) between
the reader's fetch and its cache_set, the reader will cache a value
that is already stale.  That stale value stays until the next write or
until the TTL expires.

Add read_through_cache, which closes this race by marking the slot
before filling it, using CAS semantics:

- On a miss, cache_add a sentinel.  The cas id that memcached
  returns for it identifies this reader's claim.
- Fetch from the database.
- Store the value with a cas against that id.

A delete during the fetch changes the slot's cas id, as does a
delete followed by another reader's claim.  Either way the cas
fails, and the stale value is not cached.

A reader that finds a sentinel already in the slot, or that loses the
add, fetches from the database and leaves the cache alone.  A fetch
that raises an exception releases its claim (by removing the
sentinel), so a failed lookup does not leave the key uncacheable until
the sentinel expires.

This is enou

**File**: `docs/subsystems/caching.md` (modified, +8/-0)
```diff
@@ -213,6 +213,14 @@ time when debugging, since developers don't need to think about things
 like whether some test changed Hamlet's email address and that's why
 login is broken.
 
+The backend tests don't talk to a real memcached server. They use an
+in-process cache backend, `CASCapableLocMemCache` in
+`zerver/lib/test_cache_backends.py`, which implements the memcached
+operations that `zerver/lib/cache.py` relies on. This means that the
+small amount of code in `zerver/lib/cache.py` that is specific to our
+production memcached client is only tested using mocks. If you change
+it, test it manually against memcached in the development environment.
+
 More full-stack test suites like `test-js-with-puppeteer` or `test-api`
 use a similar strategy (set a random `KEY_PREFIX` at the start of the
 test run).
```

**File**: `zerver/lib/cache.py` (modified, +249/-2)
```diff
@@ -17,7 +17,7 @@
 from django.core.cache import caches
 from django.core.cache.backends.base import BaseCache
 from django.db.models import Q, QuerySet
-from typing_extensions import ParamSpec
+from typing_extensions import ParamSpec, override
 
 from scripts.lib.zulip_tools import DEPLOYMENTS_DIR, get_recent_deployments
 
@@ -38,6 +38,16 @@
 remote_cache_total_time = 0.0
 remote_cache_total_requests = 0
 
+# Counters for the read-through mark-then-fill path in read_through_cache().
+# These are in-process only; they match the existing
+# remote_cache_total_requests convention rather than introducing a separate
+# statsd pipeline.
+_cache_fill_hit = 0
+_cache_fill_won = 0
+_cache_fill_race_detected = 0
+_cache_fill_claim_lost = 0
+_cache_fill_saw_sentinel = 0
+
 
 def get_remote_cache_time() -> float:
     return remote_cache_total_time
@@ -47,6 +57,24 @@ def get_remote_cache_requests() -> int:
     return remote_cache_total_requests
 
 
+def get_cache_fill_counts() -> dict[str, int]:
+    """Counters for read_through_cache outcomes.
+
+    race_detected counts misses where the reader's cas() failed (or the
+    sentinel disappeared between add and gets) -- i.e., a writer's
+    delete() landed during the fill.  A nonzero value here is the
+    point: it's a race that would previously have written a stale value
+    into the cache and is now being correctly rejected.
+    """
+    return {
+        "hit": _cache_fill_hit,
+        "won": _cache_fill_won,
+        "race_detected": _cache_fill_race_detected,
+        "claim_lost": _cache_fill_claim_lost,
+        "saw_sentinel": _cache_fill_saw_sentinel,
+    }
+
+
 def remote_cache_stats_start() -> None:
     global remote_cache_time_start
     remote_cache_time_start = time.time()
@@ -284,6 +312,10 @@ def cache_get(key: str, cache_name: str | None = None) -> Any:
     cache_backend = get_cache_backend(cache_name)
     ret = cache_backend.get(final_key)
     remote_cache_stats_finish()
+    if isinstance(ret, _CacheFillSentinel):
+        # A read_through_cache fill is in progress (or recently aborted);
+        # the sentinel is an internal marker, not a value to return.
+        return None
     return ret
 
 
@@ -294,7 +326,11 @@ def cache_get_many(keys: list[str], cache_name: str | None = None) -> dict[str,
     remote_cache_stats_start()
     ret = get_cache_backend(cache_name).get_many(keys)
     remote_cache_stats_finish()
-    return {key.removeprefix(KEY_PREFIX): value for key, value in ret.items()}
+    return {
+        key.removeprefix(KEY_PREFIX): value
+        for key, value in ret.items()
+        if not isinstance(value, _CacheFillSentinel)
+    }
 
 
 def safe_cache_get_many(keys: list[str], cache_name: str | None = None) -> dict[str, Any]:
@@ -369,6 +405,217 @@ def cache_delete_many(items: Iterable[str], cache_name: str | None = None) -> No
     remote_cache_stats_finish()
 
 
+def _get_cache_fill_sentinel() -> "_CacheFillSentinel":
+    return _CACHE_FILL_SENTINEL
+
+
+class _CacheFillSentinel:
+    """Marker stored during a read-through fill to detect concurrent invalidation.
+
+    read_through_cache() writes this value via add(get_cas=True), keeps the
+    cas id memcached returns, and later cas-commits the fetched value with
+    that cas id.  If a writer's delete() (or any other write) intervenes,
+    the slot's cas changes, and the cas-commit fails atomically -- so the
+    (potentially stale) value is not cached.  The cas id is the ownership
+    token; the sentinel value just needs to be a non-collidable placeholder.
+
+    The sentinel pickles to a stable singleton via _get_cache_fill_sentinel
+    so identity / isinstance checks work after a memcached round-trip.
+    """
+
+    __slots__ = ()
+
+    @override
+    def __reduce__(self) -> tuple[Any, tuple[Any, ...]]:
+        return (_get_cache_fill_sentinel, ())
+
+
+_CACHE_FILL_SENTINEL = _CacheFillSentinel()
+
+
+# Lifetime of the sentinel slot during a fill.  Must exceed any plausible
+# DB fetch; short enough that a crashed filler doesn't block the key for long.
+CACHE_FILL_SENTINEL_TIMEOUT = 30
+
+
+def _backend_gets(backend: BaseCache, pre_make_key: str) -> tuple[Any, int | None]:
+    """Memcached gets(); returns (None, None) on miss."""
+    if hasattr(backend, "gets"):
+        return backend.gets(pre_make_key)
+    raw_key = backend.make_key(pre_make_key)
+    return backend._cache.gets(raw_key)  # type: ignore[attr-defined] # not in stubs
+
+
+def _backend_cas(
+    backend: BaseCache, pre_make_key: str, value: Any, cas_id: int, timeout: int | None
+) -> bool:
+    """Memcached cas(): conditional set keyed on a matching cas_token."""
+    if hasattr(backend, "cas"):
+        return backend.cas(pre_make_key, value, cas_id, timeout)
+    raw_key = backend.make_key(pre_make_key)
+    return backend._cache.cas(  # type: ignore[attr-defined] # not in stubs
+        raw_key, value, cas_id, backend.get_backend_timeout(timeout)
+    )
+
+
+def _backend_add(
+    backend: B
```

**File**: `zerver/tests/test_cache.py` (modified, +282/-0)
```diff
@@ -1,23 +1,36 @@
+import threading
+from datetime import datetime, timedelta, timezone
 from unittest.mock import Mock, patch
 
+import time_machine
 from bmemcached.exceptions import MemcachedException
 from django.conf import settings
 from django.core.cache import caches
 from django.db.models import QuerySet
 from typing_extensions import override
 
 from zerver.apps import flush_cache
+from zerver.lib import cache as cache_module
 from zerver.lib.cache import (
+    _CACHE_FILL_SENTINEL,
+    CACHE_FILL_SENTINEL_TIMEOUT,
     MEMCACHED_MAX_KEY_LENGTH,
     InvalidCacheKeyError,
+    _CacheFillSentinel,
     bulk_cached_fetch,
+    cache_add,
+    cache_cas,
     cache_delete,
+    cache_delete_cas,
     cache_delete_many,
     cache_get,
     cache_get_many,
+    cache_gets,
     cache_set,
     cache_set_many,
     cache_with_key,
+    get_cache_fill_counts,
+    read_through_cache,
     safe_cache_get_many,
     safe_cache_set_many,
     user_profile_by_id_cache_key,
@@ -227,6 +240,60 @@ def test_set_many_cache_exception(self) -> None:
             self.assertIn("Out of memory during read", logs.output[0])
 
 
+class BmemcachedBridgeTest(ZulipTestCase):
+    """The CAS helpers reach into django-bmemcached's raw client via
+    `._cache` when the backend has no gets/cas/add_cas of its own.  The
+    test suite's backend does have them, so pin the production contract
+    against a mock shaped like django-bmemcached's wrapper."""
+
+    def _bmemcached_like_backend(self) -> Mock:
+        backend = Mock(spec=["make_key", "get_backend_timeout", "_cache"])
+        backend.make_key.side_effect = lambda key: "raw:" + key
+        backend.get_backend_timeout.return_value = 321
+        return backend
+
+    def test_gets_cas_add_route_to_raw_client(self) -> None:
+        backend = self._bmemcached_like_backend()
+        backend._cache.gets.return_value = ("stored", 7)
+        backend._cache.cas.return_value = True
+        backend._cache.add.return_value = (True, 8)
+        with patch("zerver.lib.cache.get_cache_backend", return_value=backend):
+            self.assertEqual(cache_gets("key"), ("stored", 7))
+            backend._cache.gets.assert_called_once_with("raw:" + cache_module.KEY_PREFIX + "key")
+
+            self.assertTrue(cache_cas("key", ("value",), 7, timeout=30))
+            backend._cache.cas.assert_called_once_with(
+                "raw:" + cache_module.KEY_PREFIX + "key", ("value",), 7, 321
+            )
+
+            self.assertEqual(cache_add("key", _CACHE_FILL_SENTINEL, 30), (True, 8))
+            backend._cache.add.assert_called_once_with(
+                "raw:" + cache_module.KEY_PREFIX + "key", _CACHE_FILL_SENTINEL, 321, get_cas=True
+            )
+
+            cache_delete_cas("key", 8)
+            backend._cache.delete.assert_called_once_with(
+                "raw:" + cache_module.KEY_PREFIX + "key", 8
+            )
+
+    def test_add_and_cas_log_memcached_exceptions(self) -> None:
+        backend = self._bmemcached_like_backend()
+        backend._cache.add.side_effect = MemcachedException(b"Out of memory", 130)
+        backend._cache.cas.side_effect = MemcachedException(b"Out of memory", 130)
+        backend._cache.delete.side_effect = MemcachedException(b"Out of memory", 130)
+        with (
+            patch("zerver.lib.cache.get_cache_backend", return_value=backend),
+            self.assertLogs("", level="INFO") as logs,
+        ):
+            self.assertEqual(cache_add("key", _CACHE_FILL_SENTINEL, 30), (False, None))
+            self.assertFalse(cache_cas("key", ("value",), 7))
+            cache_delete_cas("key", 7)
+        self.assert_length(logs.output, 3)
+        self.assertIn("Error while storing to cache", logs.output[0])
+        self.assertIn("Error while storing to cache", logs.output[1])
+        self.assertIn("Error while deleting from cache", logs.output[2])
+
+
 class SafeCacheFunctionsTest(ZulipTestCase):
     def test_safe_cache_functions_with_all_good_keys(self) -> None:
         items = {
@@ -439,3 +506,218 @@ def test_add_is_atomic(self) -> None:
         self.assertTrue(self.backend.add(self.key, "first"))
         self.assertFalse(self.backend.add(self.key, "second"))
         self.assertEqual(self.backend.get(self.key), "first")
+
+
+class ReadThroughCacheTest(ZulipTestCase):
+    """Tests for read_through_cache() and its mark-then-fill race protection."""
+
+    @override
+    def setUp(self) -> None:
+        super().setUp()
+        self.key = "ReadThroughCacheTest:key"
+        cache_delete(self.key)
+        # Snapshot counters so assertions can compare deltas.
+        self._counts_before = get_cache_fill_counts()
+
+    def _delta(self, name: str) -> int:
+        return get_cache_fill_counts()[name] - self._counts_before[name]
+
+    def test_hit_returns_cached_value(self) -> None:
+        cache_set(self.key, "stored")
+        fetcher = Mock()
+        result = read_through_cache(self.key, fetcher)
+        self.asse
```

---

### Incident Patch 2: `cc4aa708` (2026-11-24)
**Commit Message**: markdown: Fix data tables with a nested table losing their columns.

Since 7bda9bb0e6, any HTML table containing another table has been
treated as page layout and converted as blocks. A data table with a
header row and a nested table in one of its cells therefore lost its
columns and became one paragraph per cell. AWS cost anomaly emails
have this structure.

Such a table now stays a Markdown table, provided that it starts
with a row of column headers and converts to a valid Markdown table
that keeps all of its content. Tables nested inside it are converted
as blocks, so their content lands in the enclosing cell on one line,
as a Markdown table cell requires.

Every other table containing a table is still converted as blocks.
That includes a table whose <th> cells aren't a header row, such as
a banner cell above the content of a layout table. It also includes
a table with a header row that has, for example, a row with more
columns than the header row, as Zulip's Markdown drops the extra
cells.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>
Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `zerver/lib/markdown/from_html.py` (modified, +120/-4)
```diff
@@ -5,12 +5,122 @@
 from urllib.parse import urlsplit
 
 import markdownify
-from bs4 import BeautifulSoup, MarkupResemblesLocatorWarning, Tag
+from bs4 import BeautifulSoup, Comment, MarkupResemblesLocatorWarning, Tag
 from typing_extensions import override
 
 from zerver.lib.markdown import get_markdown_link_for_url, sanitize_url
 
 
+def is_data_table(table: Tag) -> bool:
+    """Whether the table has a row of column headers, and converts to a
+    valid Markdown table that keeps all of its content.
+    """
+
+    def has_only_children(parent: Tag, names: list[str]) -> bool:
+        for child in parent.children:
+            if isinstance(child, Tag):
+                if child.name not in names:
+                    return False
+            elif not isinstance(child, Comment) and str(child).strip():
+                return False
+        return True
+
+    def get_cells(row: Tag) -> list[Tag]:
+        return row.find_all(["th", "td"], recursive=False)
+
+    def is_all_th(row: Tag) -> bool:
+        return all(cell.name == "th" for cell in get_cells(row))
+
+    def get_column_count(row: Tag) -> int | None:
+        column_count = 0
+        for cell in get_cells(row):
+            colspan = cell.get("colspan", "1")
+            # Four digits cover every colspan value that HTML allows.
+            if not isinstance(colspan, str) or not colspan.isdecimal() or len(colspan) > 4:
+                return None
+            column_count += max(1, int(colspan))
+        return column_count
+
+    own_parts = [
+        part
+        for part in table.find_all(["thead", "tbody", "tfoot", "tr", "th", "td"])
+        if part.find_parent("table") is table
+    ]
+    rows = [part for part in own_parts if part.name == "tr"]
+
+    # Apart from a <colgroup> of <col> elements before its rows, the table
+    # must hold only <thead> and <tbody> sections, rows of cells, and what
+    # is inside the cells. markdownify converts other content to text
+    # between the rows, and a stray row, section or cell inside a cell to
+    # a row or cell.
+    if not rows or not has_only_children(table, ["colgroup", "thead", "tbody", "tr"]):
+        return False
+    if not all(
+        has_only_children(colgroup, ["col"])
+        and colgroup.find_previous_sibling(["thead", "tbody", "tr"]) is None
+        for colgroup in table.find_all("colgroup", recursive=False)
+    ):
+        return False
+    for part in own_parts:
+        assert part.parent is not None
+        if part.name == "tr":
+            in_section = part.parent is table or part.parent.name in ["thead", "tbody"]
+            is_valid = in_section and has_only_children(part, ["th", "td"])
+        elif part.name in ["th", "td"]:
+            is_valid = part.parent.name == "tr"
+        else:
+            is_valid = part.parent is table and has_only_children(part, ["tr"])
+        if not is_valid:
+            return False
+
+    # A link, or a stray cell that has no table around it, can't hold a
+    # table.
+    if table.find_parent(["a", "th", "td"]) is not None:
+        return False
+    # markdownify doesn't escape "|" in text, links or images.
+    if "|" in table.get_text():
+        return False
+    for element in table.find_all(["a", "img"]):
+        if any("|" in str(value) for value in element.attrs.values()):
+            return False
+
+    header_row, *later_rows = rows
+    header_section = header_row.parent
+    assert header_section is not None
+    # Page layout tables also use <th>, for a banner spanning the table or
+    # for a cell that wraps a whole column of content, so require at least
+    # two header cells with no tables inside them.
+    if len(get_cells(header_row)) < 2 or header_row.find("table") is not None:
+        return False
+    # markdownify's convert_tr converts a row to the header row only when
+    # it is the first element of its section and is all <th> or the only
+    # row of a <thead>.
+    if header_row.find_previous_sibling() is not None:
+        return False
+    is_only_thead_row = header_section.name == "thead" and len(header_section.find_all("tr")) == 1
+    if not is_only_thead_row and not is_all_th(header_row):
+        return False
+
+    header_column_count = get_column_count(header_row)
+    if header_column_count is None:
+        return False
+    for row in later_rows:
+        # Every row needs cells, and no more columns than the header row,
+        # as Zulip's Markdown drops a row's cells beyond that.
+        column_count = get_column_count(row)
+        if column_count is None or not 1 <= column_count <= header_column_count:
+            return False
+        # markdownify starts another header at the first row of each later
+        # section, except for a <tbody> after a <thead> that doesn't start
+        # with a row of <th>.
+        if row.find_previous_sibling() is not None:
+            continue
+        assert row.parent is not None
+        if row.parent.name != "tbody" or heade
```

**File**: `zerver/tests/test_markdown.py` (modified, +309/-0)
```diff
@@ -4310,3 +4310,312 @@ def test_nested_layout_tables(self) -> None:
             convert_html_to_markdown(html),
             "Outer layout\n\nInner layout\n\n| Name |\n| --- |\n| Alice |",
         )
+
+    def test_table_with_header_row_and_nested_table(self) -> None:
+        # A table with a header row holds data, even when one of its cells
+        # contains another table. The nested table is converted as blocks
+        # despite having a header row of its own.
+        nested_table = (
+            "<table>"
+            "<tr><th>Region</th><th>Impact</th></tr>"
+            "<tr><td>us-east-1</td><td>$5</td></tr>"
+            "</table>"
+        )
+        # The nested table's cells are joined with two spaces.
+        expected_markdown = (
+            "| Service | Root causes |\n| --- | --- |\n| Compute | Region  Impact  us-east-1  $5 |"
+        )
+        body_row = f"<tr><td>Compute</td><td>{nested_table}</td></tr>"
+        th_row = "<tr><th>Service</th><th>Root causes</th></tr>"
+        # Cells in <thead> are column headers even when they are <td>.
+        td_row = "<tr><td>Service</td><td>Root causes</td></tr>"
+        for html in [
+            f"<table>{th_row}{body_row}</table>",
+            f"<table><tbody>{th_row}<!-- comment -->{body_row}</tbody></table>",
+            f"<table><thead>{th_row}</thead><tbody>{body_row}</tbody></table>",
+            f"<table><thead>{td_row}</thead><tbody>{body_row}</tbody></table>",
+            f"<table><thead>{th_row}</thead>{body_row}</table>",
+            f"<table><colgroup><col><col></colgroup><thead>{th_row}</thead>{body_row}</table>",
+        ]:
+            self.assertEqual(convert_html_to_markdown(html), expected_markdown)
+
+        # A second <tbody>, and a row as wide as a header row with a colspan.
+        html = (
+            "<table>"
+            '<thead><tr><th>Service</th><th colspan="2">Root causes</th></tr></thead>'
+            f"<tbody>{body_row}</tbody>"
+            "<tbody><tr><td>Storage</td><td>None</td><td>$0</td></tr></tbody>"
+            "</table>"
+        )
+        self.assertEqual(
+            convert_html_to_markdown(html),
+            "| Service | Root causes | |\n| --- | --- | --- |\n"
+            "| Compute | Region  Impact  us-east-1  $5 |\n"
+            "| Storage | None | $0 |",
+        )
+
+    def test_table_with_header_row_and_malformed_nested_table(self) -> None:
+        # Rows without cells in a nested table don't matter, as the nested
+        # table is converted as blocks.
+        html = (
+            "<table>"
+            "<tr><th>Service</th><th>Root causes</th></tr>"
+            "<tr><td>Compute</td><td>"
+            "<table><tr><p>Region: us-east-1</p><p>Impact: $5</p></tr></table>"
+            "</td></tr>"
+            "</table>"
+        )
+        self.assertEqual(
+            convert_html_to_markdown(html),
+            "| Service | Root causes |\n| --- | --- |\n| Compute | Region: us-east-1  Impact: $5 |",
+        )
+
+        # The markup of an AWS cost anomaly email: header cells that are
+        # <td> in a <thead>, a body row without a <tbody>, and a nested
+        # table whose rows hold <div>s with a <br> between the rows.
+        html = (
+            "<table>"
+            "<thead><tr><td>Service</td><td>Root causes</td></tr></thead>"
+            "<tr><td>Compute</td><td>"
+            "<table>"
+            "<tr><div>Region: us-east-1</div><div>Impact: $5</div></tr>"
+            "<br/>"
+            "<tr><div>Region: us-west-2</div><div>Impact: $3</div></tr>"
+            "</table>"
+            "</td></tr>"
+            "</table>"
+        )
+        self.assertEqual(
+            convert_html_to_markdown(html),
+            "| Service | Root causes |\n| --- | --- |\n"
+            "| Compute | Region: us-east-1  Impact: $5   Region: us-west-2  Impact: $3 |",
+        )
+
+    def test_table_with_header_row_inside_layout_table(self) -> None:
+        # Only the outermost table is layout. The table with a header row
+        # stays a Markdown table, and the table in its cell is converted
+        # as blocks.
+        html = (
+            "<table><tr><td>"
+            "Outer layout"
+            "<table>"
+            "<tr><th>Name</th><th>Teams</th></tr>"
+            "<tr><td>Alice</td><td><table><tr><td>Design</td></tr></table></td></tr>"
+            "</table>"
+            "</td></tr></table>"
+        )
+        self.assertEqual(
+            convert_html_to_markdown(html),
+            "Outer layout\n\n| Name | Teams |\n| --- | --- |\n| Alice | Design |",
+        )
+
+    def test_layout_table_with_th_that_is_not_a_header_row(self) -> None:
+        # A table containing another table is still layout when its <th>
+        # cells aren't a row of column headers that can become the header
+        # row of a Markdown table.
+        nested_table = (
+            "<table>"
+            "<tr><th>Name</th><th>Role</th></tr>"
+            "<tr><td>Alic
```

---

### Incident Patch 3: `49f22627` (2026-10-19)
**Commit Message**: events: Require a pydantic event in send_event_on_commit.

Every call site now constructs an event model, so the dict overload
on send_event_on_commit, send_event_rollback_unsafe and _event_to_dict
is dead. Narrowing the parameter to BaseEvent makes mypy enforce that
any new event has a declared schema in zerver/lib/event_types.py.

The port routing moves to _send_event_dict_rollback_unsafe, which
takes the serialized dict, so that the on_commit callback no longer
needs send_event_rollback_unsafe to accept one.

Co-Authored-By: Claude Fable 5.1 <[REDACTED_EMAIL]>

**File**: `docs/subsystems/events-system.md` (modified, +25/-25)
```diff
@@ -51,16 +51,16 @@ problems in a scalable, correct, and predictable way.
 ## Generation system
 
 Zulip's generation system is built around a Python function,
-`send_event_on_commit(realm, event, users)`. It accepts the realm (used for
-sharding), the event data structure (just a Python dictionary with
-some keys and value; `type` is always one of the keys but the rest
-depends on the specific event) and a list of user IDs for the users
-whose clients should receive the event. In special cases such as
-message delivery, the list of users will instead be a list of dicts
-mapping user IDs to user-specific data like whether that user was
-mentioned in that message. The data passed to `send_event_on_commit` are
-simply marshalled as JSON and placed in the `notify_tornado` RabbitMQ
-queue to be consumed by the delivery system.
+`send_event_on_commit(realm, event, users)`. It accepts the realm (used
+for sharding), the event (an instance of one of the Pydantic models in
+`zerver/lib/event_types.py`, which declare the fields of each event
+type) and a list of user IDs for the users whose clients should receive
+the event. In special cases such as message delivery, the list of users
+will instead be a list of dicts mapping user IDs to user-specific data
+like whether that user was mentioned in that message. The data passed
+to `send_event_on_commit` are simply marshalled as JSON and placed in
+the `notify_tornado` RabbitMQ queue to be consumed by the delivery
+system.
 
 Usually, this list of users is one of 3 things:
 
@@ -353,25 +353,25 @@ things like database ids. So instead, we just verify the "schema"
 of the event(s). We use a schema checker like `check_default_streams`
 to validate the types of the data.
 
-If you are creating a new event format, then you will have to
-write your own schema checker in `event_schema.py`. Here is
-the example relevant to our example:
+If you are creating a new event format, first declare its Pydantic
+model in `event_types.py`; `send_event_on_commit` only accepts an
+instance of one of these models, so this is also what lets you send
+the event at all. Then make a schema checker from the model in
+`event_schema.py`. Here is the example relevant to our example:
 
 ```python
-default_streams_event = event_dict_type(
-    required_keys=[
-        ("type", Equals("default_streams")),
-        ("default_streams", ListType(DictType(basic_stream_fields))),
-    ]
-)
-check_default_streams = make_checker(default_streams_event)
+# zerver/lib/event_types.py
+class DefaultStreamsEvent(BaseEvent):
+    type: Literal["default_streams"] = "default_streams"
+    default_streams: list[int]
+
+
+# zerver/lib/event_schema.py
+check_default_streams = make_checker(DefaultStreamsEvent)
 ```
 
-Note that `basic_stream_fields` is not shown in these docs. The
-best way to understand how to write schema checkers is to read
-`event_schema.py`. There is a large block comment at the top of
-the file, and then you can skim the rest of the file to see the
-patterns.
+The best way to understand how to write these is to skim
+`event_types.py` and `event_schema.py` to see the patterns.
 
 When you create a new schema checker for a new event, you not only
 make the `test_events` test more rigorous, you also allow our other
```

**File**: `zerver/tests/test_events.py` (modified, +2/-1)
```diff
@@ -261,6 +261,7 @@
     check_user_status,
     check_user_topic,
 )
+from zerver.lib.event_types import HeartbeatEvent
 from zerver.lib.events import apply_events, fetch_initial_state_data, post_process_state
 from zerver.lib.markdown import render_message_markdown
 from zerver.lib.mention import MentionBackend, MentionData
@@ -1339,7 +1340,7 @@ def test_heartbeat_event(self) -> None:
         with self.verify_action(state_change_expected=False) as events:
             send_event_rollback_unsafe(
                 self.user_profile.realm,
-                create_heartbeat_event(),
+                HeartbeatEvent.model_validate(create_heartbeat_event()),
                 [self.user_profile.id],
             )
         check_heartbeat("events[0]", events[0])
```

**File**: `zerver/tests/test_message_delete.py` (modified, +1/-1)
```diff
@@ -1027,7 +1027,7 @@ def check_delete_message_by_sender(
 
     def test_delete_event_sent_after_transaction_commits(self) -> None:
         """
-        Tests that `send_event_rollback_unsafe` is hooked to `transaction.on_commit`.
+        Tests that `send_event_on_commit` publishes the event only after the transaction commits.
         This is important, because we don't want to end up holding locks on message rows
         for too long if the event queue runs into a problem.
         """
```

**File**: `zerver/tests/test_reactions.py` (modified, +1/-1)
```diff
@@ -1226,7 +1226,7 @@ def test_remove_event(self) -> None:
 
     def test_events_sent_after_transaction_commits(self) -> None:
         """
-        Tests that `send_event_rollback_unsafe` is hooked to `transaction.on_commit`.
+        Tests that `send_event_on_commit` publishes the event only after the transaction commits.
         This is important, because we don't want to end up holding locks on message rows
         for too long if the event queue runs into a problem.
         """
```

**File**: `zerver/tests/test_submessage.py` (modified, +1/-1)
```diff
@@ -187,7 +187,7 @@ def test_endpoint_success(self) -> None:
 
     def test_submessage_event_sent_after_transaction_commits(self) -> None:
         """
-        Tests that `send_event_rollback_unsafe` is hooked to `transaction.on_commit`.
+        Tests that `send_event_on_commit` publishes the event only after the transaction commits.
         This is important, because we don't want to end up holding locks on message rows
         for too long if the event queue runs into a problem.
         """
```

**File**: `zerver/tornado/django_api.py` (modified, +37/-39)
```diff
@@ -216,45 +216,33 @@ def send_notification_http(port: int, data: Mapping[str, Any]) -> None:
 # with the schema verified in `zerver/lib/event_schema.py`.
 #
 # See https://zulip.readthedocs.io/en/latest/subsystems/events-system.html
-#
-# The event argument accepts either a Pydantic BaseEvent or a legacy
-# dict, while we are migrating call sites. Once the migration is done,
-# this should narrow to BaseEvent so mypy enforces that every event
-# sent to clients has a complete, declared schema.
-def _event_to_dict(event: Mapping[str, Any] | BaseEvent) -> Mapping[str, Any]:
-    if isinstance(event, BaseEvent):
-        # Plain-dict events only had the keys the caller put in them. A
-        # Pydantic model has every declared field, so a naive model_dump()
-        # would add "field: null" for each optional field the caller
-        # skipped, which the dict version never sent and the OpenAPI
-        # schema rejects. exclude_unset drops those (recursively, so
-        # nested models behave the same way), but it also drops type/op,
-        # which are spelled as class defaults on the event classes; put
-        # those back.
-        data = event.model_dump(exclude_unset=True)
-        for name, field_info in type(event).model_fields.items():
-            if name not in data:
-                default = field_info.get_default(call_default_factory=True)
-                if default is not None:
-                    # Only the constant type/op discriminators (and the
-                    # legacy "operation" duplicate) are spelled as class
-                    # defaults; a default on any other field would silently
-                    # change which fields are sent by call sites that omit
-                    # it.
-                    assert name in ("type", "op", "operation")
-                    data[name] = default
-        return data
-    return event
+def _event_to_dict(event: BaseEvent) -> dict[str, Any]:
+    # A model has every declared field, so a naive model_dump() would
+    # add "field: null" for each optional field the caller skipped,
+    # which the OpenAPI schema rejects. exclude_unset drops those
+    # (recursively, so nested models behave the same way), but it also
+    # drops type/op, which are spelled as class defaults on the event
+    # classes; put those back.
+    data = event.model_dump(exclude_unset=True)
+    for name, field_info in type(event).model_fields.items():
+        if name not in data:
+            default = field_info.get_default(call_default_factory=True)
+            if default is not None:
+                # Only the constant type/op discriminators (and the
+                # legacy "operation" duplicate) are spelled as class
+                # defaults; a default on any other field would silently
+                # change which fields are sent by call sites that omit
+                # it.
+                assert name in ("type", "op", "operation")
+                data[name] = default
+    return data
 
 
-def send_event_rollback_unsafe(
+def _send_event_dict_rollback_unsafe(
     realm: Realm,
-    event: Mapping[str, Any] | BaseEvent,
+    event: Mapping[str, Any],
     users: Iterable[int] | Iterable[Mapping[str, Any]],
 ) -> None:
-    """`users` is a list of user IDs, or in some special cases like message
-    send/update or embeds, dictionaries containing extra data."""
-    event = _event_to_dict(event)
     realm_ports = get_realm_tornado_ports(realm)
     if len(realm_ports) == 1:
         port_user_map = {realm_ports[0]: list(users)}
@@ -272,21 +260,31 @@ def send_event_rollback_unsafe(
         )
 
 
+def send_event_rollback_unsafe(
+    realm: Realm,
+    event: BaseEvent,
+    users: Iterable[int] | Iterable[Mapping[str, Any]],
+) -> None:
+    """`users` is a list of user IDs, or in some special cases like message
+    send/update or embeds, dictionaries containing extra data."""
+    _send_event_dict_rollback_unsafe(realm, _event_to_dict(event), users)
+
+
 def send_event_on_commit(
     realm: Realm,
-    event: Mapping[str, Any] | BaseEvent,
+    event: BaseEvent,
     users: Iterable[int] | Iterable[Mapping[str, Any]],
 ) -> None:
-    event = _event_to_dict(event)
+    event_dict = _event_to_dict(event)
     if not settings.USING_RABBITMQ:
         # In tests, round-trip the event through JSON, as happens with
         # RabbitMQ.  zerver.lib.queue also enforces this, but the
         # on-commit nature of the event sending makes it difficult to
         # trace which event was at fault -- so we also check it
         # immediately, here.
         try:
-            event = orjson.loads(orjson.dumps(event))
+            event_dict = orjson.loads(orjson.dumps(event_dict))
         except TypeError:
-            print(event)
+            print(event_dict)
             raise
-    transaction.on_commit(lambda: send_event_rollback_unsafe(realm, event, users))
+    transaction.on_commit(lambda: _send_event_dict_rollback_unsafe(realm, event_dict, u
```

#### Recent Merged Pull Requests:
- **PR #40865** (closed): popover: Add option to mark a single message as unread (@rohitkumar329)
- **PR #40862** (closed): Mark as unread single 40848 (@arnavarya001)
- **PR #40861** (closed): Topic tooltip fix 40026 (@arnavarya001)
- **PR #40860** (closed): bootstrap_typeahead: Ignore selection keys during IME composition. (@Circe-Trinity)
- **PR #40858** (closed): scim: Lower log severity for unsupported ServiceProviderConfig requests. (@AbhaySharma2009)
- **PR #40856** (closed): [small feat]: Mark single message unread #40848 (@HafizAhmad-dev)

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

## X. cache: Add read-through helper with stale-cache race protection.

**RULE**:
When implementing operations in `docs/subsystems/caching.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zulip/zulip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d116c7c6`: cache: Add read-through helper with stale-cache race protection.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/subsystems/caching.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
The backend tests don't talk to a real memcached server. They use an
in-process cache backend, `CASCapableLocMemCache` in
`zerver/lib/test_cache_backends.py`, which implements the memcached
operations that `zerver/lib/cache.py` relies on. This means that the
small amount of code in `zerver/lib/cache.py` that is specific to our
production memcached client is only tested using mocks. If you change
it, test it manually against memcached in the development environment.

```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d116c7c6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
