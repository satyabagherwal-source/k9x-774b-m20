# Domain G — Architecture Intelligence: Architecture Intelligence: zulip-zulip-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zulip-zulip-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T07:50:56.524Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zulip-zulip-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zulip-zulip-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T07:50:56.524Z`  
> **Learning ID**: `LEARN-EVO-zulip-zulip-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zulip-zulip-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zulip-zulip-learnings.md`  
> **Source**: github ([https://github.com/zulip/zulip](https://github.com/zulip/zulip))  
> **Source Version**: `c34b9078`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T13:40:34.212Z  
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
> **Harvest Timestamp**: 2026-12-26T13:40:34.207Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zulip/zulip`
- **Description**: Zulip server and web application. Open-source team chat that helps teams stay productive and focused.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md
- **Stars / Engagement**: 26559 stars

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
- **Issue #41141** (2026-12-25): **[ bug] IndexError when a PR title or tag name is empty · Issue #40842 · zulip/zulip during repeated runs**
  *Symptoms*: **Zulip Server and web app version:**  Local development
  **Post-Mortem & Fix Analysis**:
  > @zulipbot  claim 
  > @spacesyntaxwho You have attempted to claim an issue without the label "help wanted". To learn how to pick up issues, please work through all the "Prior to picking up your first issue" sections of the [Zulip contributor guide](https://zulip.readthedocs.io/en/latest/contributing/index.html).  Please be mindful that attempting to claim issues that aren't available wastes time for other Zulip community members.  <!-- claimBlock --> 

- **Issue #41129** (2026-12-25): **[ai] echo: Fix duplicate copy of a just-sent message.**
  *Symptoms*: <!-- claude-projects-attribution: {"github_login":"amanagr"} -->  Fixes: #21921  A message we just sent could show up twice in a view, with the same ID on both copies. The steps are:  1. The web app shows the local echo under a temporary ID, such as `1000.01`. 2. A `GET /messages` response includes the same message under its server ID, before the send response or the message event has arrived. The IDs differ, so both copies stay in the list. 3. The local echo gets its server ID, and the list now has two messages with that ID.  This drops the fetched copy in step 3. It also makes lists that only have the fetched copy use the object that `message_store` keeps, so that later edits reach them.  **Technical choices and concerns:**  - An earlier attempt, #38735, deduplicated when messages are added to a list. That can't catch this case, because the IDs still differ then. - Between steps 2 and 3, both copies are still briefly visible. We can't tell that they are the same message until we learn its server ID. - The local echo is kept, rather than the fetched copy, because `message_store` already keeps it. The message's event arrives later and updates its content and flags.  **How changes were tested:**  - [x] New node tests run all five possible orders of the fetch, the send response and the message event, using the real `echo`, `message_store` and `MessageListData` code. They fail without this fix. - [x] The existing node tests for `echo`, `compose` and the message list, event, fetc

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

### Incident Patch 1: `b49387ab` (2026-11-09)
**Commit Message**: message_edit, message_delete: Fix time limits under client clock skew.

The web app decided whether a message was still within the realm's
limits for editing, moving, and deleting by comparing the message's
server-generated timestamp against the client's clock. A client
whose clock ran fast hid these options early, even though the server
would still accept them. One whose clock ran slow kept offering them
past the deadline, and the server then rejected them.

These checks now use the estimate of the server's clock. Locally
echoed messages are timestamped with it too, so that a message just
sent is held to the same limits before the server's timestamp
arrives. Its displayed time also no longer jumps by the clock
difference then.

Fixes #21717.

Co-authored-by: VishvakR <[REDACTED_EMAIL]>
Co-Authored-By: Aman Agrawal <[REDACTED_EMAIL]>
Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `web/src/echo.ts` (modified, +2/-1)
```diff
@@ -31,6 +31,7 @@ import * as pm_list from "./pm_list.ts";
 import * as recent_view_data from "./recent_view_data.ts";
 import * as rows from "./rows.ts";
 import * as sent_messages from "./sent_messages.ts";
+import * as server_time from "./server_time.ts";
 import {current_user} from "./state_data.ts";
 import * as stream_data from "./stream_data.ts";
 import * as stream_list from "./stream_list.ts";
@@ -281,7 +282,7 @@ export function insert_local_message(
         sender_email: people.my_current_email(),
         sender_full_name: people.my_full_name(),
         avatar_url: people.small_avatar_url_for_person(current_user),
-        timestamp: Date.now() / 1000,
+        timestamp: server_time.now(),
         local_id: local_id_float.toString(),
         locally_echoed: true,
         id: local_id_float,
```

**File**: `web/src/message_delete.ts` (modified, +2/-1)
```diff
@@ -8,6 +8,7 @@ import * as dialog_widget from "./dialog_widget.ts";
 import {$t, $t_html} from "./i18n.ts";
 import type {Message} from "./message_store.ts";
 import * as people from "./people.ts";
+import * as server_time from "./server_time.ts";
 import * as settings_data from "./settings_data.ts";
 import {realm} from "./state_data.ts";
 import * as stream_data from "./stream_data.ts";
@@ -80,7 +81,7 @@ export function get_deletability(message: Message): boolean {
     }
 
     if (
-        realm.realm_message_content_delete_limit_seconds + (message.timestamp - Date.now() / 1000) >
+        realm.realm_message_content_delete_limit_seconds + (message.timestamp - server_time.now()) >
         0
     ) {
         return true;
```

**File**: `web/src/message_edit.ts` (modified, +6/-5)
```diff
@@ -53,6 +53,7 @@ import * as resize from "./resize.ts";
 import * as resolved_topic from "./resolved_topic.ts";
 import * as rows from "./rows.ts";
 import * as saved_snippets_ui from "./saved_snippets_ui.ts";
+import * as server_time from "./server_time.ts";
 import * as settings_components from "./settings_components.ts";
 import {current_user, realm} from "./state_data.ts";
 import * as stream_data from "./stream_data.ts";
@@ -142,7 +143,7 @@ export function is_topic_editable(message: Message, edit_limit_seconds_buffer =
     return (
         realm.realm_move_messages_within_stream_limit_seconds +
             edit_limit_seconds_buffer +
-            (message.timestamp - Date.now() / 1000) >
+            (message.timestamp - server_time.now()) >
         0
     );
 }
@@ -211,7 +212,7 @@ export function is_content_editable(message: Message, edit_limit_seconds_buffer
         realm.realm_message_content_edit_limit_seconds === null ||
         realm.realm_message_content_edit_limit_seconds +
             edit_limit_seconds_buffer +
-            (message.timestamp - Date.now() / 1000) >
+            (message.timestamp - server_time.now()) >
             0
     ) {
         return true;
@@ -224,7 +225,7 @@ export function remaining_content_edit_time(message: Message): number {
         return 0;
     }
     const limit_seconds = realm.realm_message_content_edit_limit_seconds ?? Infinity;
-    return limit_seconds + (message.timestamp - Date.now() / 1000);
+    return limit_seconds + (message.timestamp - server_time.now());
 }
 
 export function is_stream_editable(message: Message, edit_limit_seconds_buffer = 0): boolean {
@@ -257,7 +258,7 @@ export function is_stream_editable(message: Message, edit_limit_seconds_buffer =
     return (
         realm.realm_move_messages_between_streams_limit_seconds +
             edit_limit_seconds_buffer +
-            (message.timestamp - Date.now() / 1000) >
+            (message.timestamp - server_time.now()) >
         0
     );
 }
@@ -272,7 +273,7 @@ export function remaining_message_move_time(message: Message): number {
     }
 
     const limit_seconds = realm.realm_move_messages_within_stream_limit_seconds ?? Infinity;
-    return limit_seconds + (message.timestamp - Date.now() / 1000);
+    return limit_seconds + (message.timestamp - server_time.now());
 }
 
 export function stream_and_topic_exist_in_edit_history(
```

**File**: `web/tests/echo.test.cjs` (modified, +6/-1)
```diff
@@ -99,6 +99,7 @@ const echo = zrequire("echo");
 const echo_state = zrequire("echo_state");
 const people = zrequire("people");
 const pm_conversations = zrequire("pm_conversations");
+const server_time = zrequire("server_time");
 const {set_current_user, set_realm} = zrequire("state_data");
 const stream_data = zrequire("stream_data");
 const stream_topic_history = zrequire("stream_topic_history");
@@ -491,6 +492,9 @@ run_test("update_message_lists", () => {
 run_test("insert_local_message streams", ({override}) => {
     const fake_now = 555;
     clock.setSystemTime(new Date(fake_now * 1000));
+    // Local echoes are timestamped by the server's clock, which here
+    // is an hour ahead of the client's.
+    server_time.update_offset(fake_now + 3600, server_time.get_request_start());
 
     const local_id_float = 101.01;
 
@@ -509,7 +513,7 @@ run_test("insert_local_message streams", ({override}) => {
     const insert_new_messages = (message_data) => {
         const [message] = message_data.raw_messages;
         assert.equal(message.display_recipient, "general");
-        assert.equal(message.timestamp, fake_now);
+        assert.equal(message.timestamp, fake_now + 3600);
         assert.equal(message.sender_email, "iago@zulip.com");
         assert.equal(message.sender_full_name, "Iago");
         assert.equal(message.sender_id, 123);
@@ -530,6 +534,7 @@ run_test("insert_local_message streams", ({override}) => {
     assert.ok(render_called);
     assert.ok(get_topic_links_called);
     assert.ok(insert_message_called);
+    server_time.clear_for_testing();
 });
 
 run_test("insert_local_message direct message", ({override}) => {
```

**File**: `web/tests/message_delete.test.cjs` (modified, +25/-1)
```diff
@@ -6,11 +6,12 @@ const {make_user_group} = require("./lib/example_group.cjs");
 const {make_realm} = require("./lib/example_realm.cjs");
 const {make_stream} = require("./lib/example_stream.cjs");
 const {make_user, Role} = require("./lib/example_user.cjs");
-const {mock_esm, zrequire} = require("./lib/namespace.cjs");
+const {clock, mock_esm, zrequire} = require("./lib/namespace.cjs");
 const {run_test} = require("./lib/test.cjs");
 const {page_params} = require("./lib/zpage_params.cjs");
 
 const message_delete = zrequire("message_delete");
+const server_time = zrequire("server_time");
 const stream_data = zrequire("stream_data");
 const people = zrequire("people");
 const {set_current_user, set_realm} = zrequire("state_data");
@@ -221,3 +222,26 @@ run_test("get_deletability", ({override}) => {
     message.sender_id = moderator.user_id;
     assert.equal(message_delete.get_deletability(message), false);
 });
+
+run_test("get_deletability uses the server's clock", ({override}) => {
+    override(realm, "realm_can_delete_own_message_group", everyone_group.id);
+    override(realm, "realm_can_delete_any_message_group", nobody_group.id);
+    override(realm, "realm_message_content_delete_limit_seconds", 600);
+    initialize_and_override_current_user(me.user_id, override);
+    const message = {sent_by_me: true, type: "private", timestamp: 5000};
+
+    // The server sent the message 50 seconds ago, by its clock, which
+    // is an hour behind the client's.
+    clock.setSystemTime((5050 + 3600) * 1000);
+    server_time.update_offset(5050, server_time.get_request_start());
+    assert.equal(message_delete.get_deletability(message), true);
+
+    // The server sent the message 650 seconds ago, by its clock, which
+    // is an hour ahead of the client's.
+    clock.setSystemTime((5650 - 3600) * 1000);
+    server_time.update_offset(5650, server_time.get_request_start());
+    assert.equal(message_delete.get_deletability(message), false);
+
+    server_time.clear_for_testing();
+    clock.reset();
+});
```

**File**: `web/tests/message_edit.test.cjs` (modified, +46/-1)
```diff
@@ -3,11 +3,12 @@
 const assert = require("node:assert/strict");
 
 const {make_realm} = require("./lib/example_realm.cjs");
-const {mock_esm, zrequire} = require("./lib/namespace.cjs");
+const {clock, mock_esm, zrequire} = require("./lib/namespace.cjs");
 const {run_test} = require("./lib/test.cjs");
 const {$} = require("./lib/zjquery.cjs");
 
 const message_edit = zrequire("message_edit");
+const server_time = zrequire("server_time");
 const {set_current_user, set_realm} = zrequire("state_data");
 
 const is_content_editable = message_edit.is_content_editable;
@@ -190,6 +191,50 @@ run_test("is_stream_editable", ({override}) => {
     assert.equal(message_edit.is_stream_editable(message), true);
 });
 
+run_test("time limits use the server's clock", ({override}) => {
+    override(realm, "realm_allow_message_editing", true);
+    override(realm, "realm_message_content_edit_limit_seconds", 600);
+    override(realm, "realm_move_messages_within_stream_limit_seconds", 600);
+    override(realm, "realm_move_messages_between_streams_limit_seconds", 600);
+    override(current_user, "is_moderator", false);
+    override(stream_data, "is_stream_archived_by_id", () => false);
+    override(stream_data, "is_empty_topic_only_channel", () => false);
+    override(stream_data, "get_sub_by_id", () => ({}));
+    override(stream_data, "user_can_move_messages_within_channel", () => true);
+    override(stream_data, "user_can_move_messages_out_of_channel", () => true);
+
+    const message = {
+        sent_by_me: true,
+        submessages: [],
+        type: "stream",
+        stream_id: 1,
+        timestamp: 5000,
+    };
+
+    // The server sent the message 50 seconds ago, by its clock, which
+    // is an hour behind the client's.
+    clock.setSystemTime((5050 + 3600) * 1000);
+    server_time.update_offset(5050, server_time.get_request_start());
+    assert.equal(is_content_editable(message), true);
+    assert.equal(message_edit.is_topic_editable(message), true);
+    assert.equal(message_edit.is_stream_editable(message), true);
+    assert.equal(message_edit.remaining_content_edit_time(message), 550);
+    assert.equal(message_edit.remaining_message_move_time(message), 550);
+
+    // The server sent the message 650 seconds ago, by its clock, which
+    // is an hour ahead of the client's.
+    clock.setSystemTime((5650 - 3600) * 1000);
+    server_time.update_offset(5650, server_time.get_request_start());
+    assert.equal(is_content_editable(message), false);
+    assert.equal(message_edit.is_topic_editable(message), false);
+    assert.equal(message_edit.is_stream_editable(message), false);
+    assert.equal(message_edit.remaining_content_edit_time(message), 0);
+    assert.equal(message_edit.remaining_message_move_time(message), 0);
+
+    server_time.clear_for_testing();
+    clock.reset();
+});
+
 run_test("stream_and_topic_exist_in_edit_history", () => {
     // A message with no edit history should always return false;
     // the message's current stream_id and topic are not compared
```

---

### Incident Patch 2: `7ced7cfe` (2026-12-22)
**Commit Message**: claude: Fix a nonexistent setting in the node coverage skill.

The skill said that COVERAGE_EXCLUDE_LINES in tools/test-js-with-node
excludes unreachable assertions. That setting has never existed, so an
agent following the skill would leave those lines failing the coverage
check. They need an istanbul ignore comment.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `.claude/skills/debug-node-coverage/SKILL.md` (modified, +3/-5)
```diff
@@ -29,8 +29,8 @@ uncovered line:
 - **Testable code**: A branch or path that can be reached with the
   right test input. Fix by adding tests.
 - **Defensive/unreachable assertion**: Code like `assert(false, ...)`
-  that exists only as a safety net. These are automatically excluded
-  by `COVERAGE_EXCLUDE_LINES` in `tools/test-js-with-node`.
+  that exists only as a safety net. Nothing excludes these
+  automatically; see Step 4.
 - **Code that is unreachable or otherwise not worth testing**:
   Mark with `// istanbul ignore next` comments. Use sparingly.
 
@@ -74,9 +74,7 @@ coverage output files to see whether it covered a target line.
 ## Key files
 
 - `tools/test-js-with-node` — Test runner, coverage enforcement,
-  `EXEMPT_FILES` list, `COVERAGE_EXCLUDE_LINES` patterns
-- `tools/coveragerc` — Python equivalent (for reference on pattern
-  style)
+  `EXEMPT_FILES` list
 - `web/tests/*.test.cjs` — All JS test files
 - `var/node-coverage/` — Generated coverage reports (HTML viewable
   at `http://zulipdev.com:9991/node-coverage/index.html`), but
```

---

### Incident Patch 3: `a85fa076` (2026-12-22)
**Commit Message**: echo: Fix duplicate copy of a just-sent message.

If a view was fetched after the server had saved a message we sent,
but before the web app learned its server ID, that message appeared
twice. This could happen when switching views just after sending.

The IDs still differ when the fetched copy is added, so it can't be
recognized as a duplicate at that point. When the local echo later
got its server ID, the list ended up with two messages with the same
ID, and both stayed until the view was rebuilt. Fix this by dropping
the fetched copy at that point.

Lists that only have the fetched copy also need to switch to the
local echo's object, because that is the one that message_store
updates for later edits. Nothing is lost by keeping the local echo,
since the events for the message are still to come.

Fixes #21921.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `web/src/echo.ts` (modified, +16/-0)
```diff
@@ -517,9 +517,15 @@ export let reify_message_id = (local_id: string, server_id: number): void => {
     message.locally_echoed = false;
 
     const opts = {old_id: Number.parseFloat(local_id), new_id: server_id};
+    const already_fetched = message_store.get(server_id) !== undefined;
 
     message_store.reify_message_id(opts);
     update_message_lists(opts);
+    if (already_fetched) {
+        // message_store now has the local echo for this id, so lists
+        // that only have the fetched copy would miss later updates.
+        replace_message_in_lists(message);
+    }
     compose_notifications.reify_message_id(opts);
     recent_view_data.reify_message_id_if_available(opts);
 
@@ -557,6 +563,16 @@ export function update_message_lists({old_id, new_id}: {old_id: number; new_id:
     }
 }
 
+function replace_message_in_lists(message: Message): void {
+    for (const msg_list of message_lists.all_rendered_message_lists()) {
+        msg_list.replace_message(message);
+    }
+
+    for (const msg_list_data of message_lists.non_rendered_data()) {
+        msg_list_data.replace_message(message);
+    }
+}
+
 export function process_from_server(messages: ServerMessage[]): ServerMessage[] {
     const msgs_to_rerender_or_add_to_narrow = [];
     // For messages that weren't locally echoed, we go through the
```

**File**: `web/src/message_list.ts` (modified, +6/-0)
```diff
@@ -731,6 +731,12 @@ export class MessageList {
         }
     }
 
+    replace_message(message: Message): void {
+        if (this.data.replace_message(message)) {
+            this.rerender_view();
+        }
+    }
+
     get_last_message_sent_by_me(): Message | undefined {
         return this.data.get_last_message_sent_by_me();
     }
```

**File**: `web/src/message_list_data.ts` (modified, +34/-5)
```diff
@@ -590,13 +590,22 @@ export class MessageListData {
     change_message_id(old_id: number, new_id: number): boolean {
         // Update our local cache that uses the old id to the new id
         const msg = this._hash.get(old_id);
-        if (msg !== undefined) {
-            this._hash.delete(old_id);
-            this._hash.set(new_id, msg);
-        } else {
+        if (msg === undefined) {
             return false;
         }
 
+        // A message we sent can be fetched before we learn its server
+        // id, in which case both the local echo and the fetched copy
+        // are in this list. We keep only the local echo.
+        const fetched_copy = this._hash.get(new_id);
+        if (fetched_copy !== undefined) {
+            this._items = this._items.filter((item) => item !== fetched_copy);
+            this._all_items = this._all_items.filter((item) => item !== fetched_copy);
+        }
+
+        this._hash.delete(old_id);
+        this._hash.set(new_id, msg);
+
         if (this._local_only.has(old_id)) {
             if (this._is_localonly_id(new_id)) {
                 this._local_only.add(new_id);
@@ -608,7 +617,27 @@ export class MessageListData {
             this._selected_id = new_id;
         }
 
-        return this.reorder_messages(new_id);
+        const reordered = this.reorder_messages(new_id);
+        return reordered || fetched_copy !== undefined;
+    }
+
+    // Makes this list use the given object for the message with its id.
+    // Returns whether the list had a different object for it.
+    replace_message(message: Message): boolean {
+        const old_message = this._hash.get(message.id);
+        if (old_message === undefined || old_message === message) {
+            return false;
+        }
+
+        if (util.get_match_topic(old_message) !== undefined) {
+            util.set_match_data(message, old_message);
+        }
+
+        const replace = (item: Message): Message => (item === old_message ? message : item);
+        this._items = this._items.map((item) => replace(item));
+        this._all_items = this._all_items.map((item) => replace(item));
+        this._hash.set(message.id, message);
+        return true;
     }
 
     reorder_messages(new_id: number): boolean {
```

**File**: `web/tests/echo.test.cjs` (modified, +2/-0)
```diff
@@ -72,6 +72,7 @@ message_lists.current = {
         },
     },
     change_message_id: noop,
+    replace_message: noop,
     add_messages: noop,
     remove_and_rerender: noop,
 };
@@ -89,6 +90,7 @@ const home_msg_list = {
     },
     preserver_rendered_state: true,
     change_message_id: noop,
+    replace_message: noop,
     add_messages: noop,
     remove_and_rerender: noop,
 };
```

**File**: `web/tests/echo_fetch_race.test.cjs` (added, +158/-0)
```diff
@@ -0,0 +1,158 @@
+"use strict";
+
+// These tests cover a message we sent being fetched from the server
+// around the time that we learn its server id. They use the real
+// message_store and MessageListData, since the interaction between
+// those modules and echo is what matters here.
+
+const assert = require("node:assert/strict");
+
+const {make_realm} = require("./lib/example_realm.cjs");
+const {make_stream} = require("./lib/example_stream.cjs");
+const {make_user} = require("./lib/example_user.cjs");
+const {mock_esm, zrequire} = require("./lib/namespace.cjs");
+const {run_test, noop} = require("./lib/test.cjs");
+
+mock_esm("../src/compose_notifications", {reify_message_id: noop});
+mock_esm("../src/drafts", {draft_model: {deleteDrafts: noop}});
+mock_esm("../src/electron_bridge", {electron_bridge: undefined});
+mock_esm("../src/recent_view_data", {reify_message_id_if_available: noop});
+mock_esm("../src/sent_messages", {mark_disparity: noop, report_event_received: noop});
+const message_lists = mock_esm("../src/message_lists", {current: undefined});
+
+const echo = zrequire("echo");
+const {Filter} = zrequire("filter");
+const message_helper = zrequire("message_helper");
+const {MessageListData} = zrequire("message_list_data");
+const message_store = zrequire("message_store");
+const people = zrequire("people");
+const {set_current_user, set_realm} = zrequire("state_data");
+const stream_data = zrequire("stream_data");
+const {initialize_user_settings} = zrequire("user_settings");
+
+set_realm(make_realm());
+initialize_user_settings({user_settings: {}});
+
+const me = make_user({user_id: 7, email: "me@example.com", full_name: "Me"});
+set_current_user(me);
+people.add_active_user(me);
+people.initialize_current_user(me.user_id);
+
+const denmark = make_stream({stream_id: 101, name: "Denmark", subscribed: true});
+stream_data.add_sub_for_tests(denmark);
+
+const old_id = 1000;
+const local_id = "1000.01";
+const server_id = 1003;
+
+function make_raw_message(id) {
+    return {
+        id,
+        type: "stream",
+        stream_id: denmark.stream_id,
+        display_recipient: denmark.name,
+        topic: "lunch",
+        sender_id: me.user_id,
+        sender_full_name: me.full_name,
+        sender_email: me.email,
+        content: "<p>hello</p>",
+        flags: ["read"],
+        reactions: [],
+        submessages: [],
+        topic_links: [],
+        timestamp: 1,
+        client: "website",
+        is_me_message: false,
+    };
+}
+
+function make_list_data() {
+    return new MessageListData({
+        excludes_muted_topics: false,
+        filter: new Filter([
+            {operator: "channel", operand: denmark.stream_id.toString()},
+            {operator: "topic", operand: "lunch"},
+        ]),
+    });
+}
+
+function test_race(label, steps) {
+    run_test(label, ({override}) => {
+        message_store.clear_for_testing();
+
+        // The local echo is only added to the first list. The second one
+        // stands for a view that didn't have the newest messages yet
+        // when the message was sent.
+        const echoed_list = make_list_data();
+        const fetched_only_list = make_list_data();
+        const rendered_list = {
+            data: echoed_list,
+            view: {change_message_id: noop, rerender_messages: noop},
+            change_message_id(old_id, new_id) {
+                echoed_list.change_message_id(old_id, new_id);
+            },
+            replace_message(message) {
+                echoed_list.replace_message(message);
+            },
+            add_messages(messages) {
+                echoed_list.add_messages(messages);
+            },
+        };
+        override(message_lists, "all_rendered_message_lists", () => [rendered_list]);
+        override(message_lists, "non_rendered_data", () => [fetched_only_list]);
+
+        const local_echo = message_helper.process_new_local_message({
+            ...make_raw_message(Number.parseFloat(local_id)),
+            local_id,
+            locally_echoed: true,
+            draft_id: "draft-1",
+            queue_id: "queue-1",
+            to: "[101]",
+            raw_content: "hello",
+            resend: false,
+            content_type: "text/html",
+        });
+        echoed_list.add_messages([local_echo], true);
+        echo.track_local_message(local_echo);
+
+        const actions = {
+            fetch() {
+                const messages = [old_id, server_id].map((id) =>
+                    message_helper.process_new_server_message(make_raw_message(id)),
+                );
+                echoed_list.add_messages(messages, true);
+                fetched_only_list.add_messages(messages, true);
+            },
+            response() {
+                echo.reify_message_id(local_id, server_id);
+            },
+            event() {
+                echo.process_from_server([{...make_raw_message(server_id), local_id}]);
+            },
+        };
+        for (const step o
```

**File**: `web/tests/message_list.test.cjs` (modified, +25/-0)
```diff
@@ -243,6 +243,31 @@ run_test("change_message_id", () => {
     assert.equal(list.change_message_id(13, 15), undefined);
 });
 
+run_test("replace_message", ({override}) => {
+    override(activity_ui, "rerender_user_sidebar_participants", noop);
+    const list = new MessageList({
+        data: new MessageListData({
+            excludes_muted_topics: false,
+            filter: new Filter([]),
+        }),
+    });
+    list.add_messages([{id: 10}, {id: 20}], {}, true);
+
+    let num_rerenders = 0;
+    list.view.rerender_preserving_scrolltop = () => {
+        num_rerenders += 1;
+    };
+    list.reselect_selected_id = noop;
+
+    const message = {id: 20};
+    list.replace_message(message);
+    assert.equal(list.get(20), message);
+    assert.equal(num_rerenders, 1);
+
+    list.replace_message(message);
+    assert.equal(num_rerenders, 1);
+});
+
 run_test("last_sent_by_me", ({override}) => {
     const list = new MessageList({
         data: new MessageListData({
```

**File**: `web/tests/message_list_data.test.cjs` (modified, +49/-0)
```diff
@@ -144,6 +144,55 @@ run_test("basics", () => {
     assert.equal(mld.has_unread_messages(), false);
 });
 
+run_test("change_message_id drops an already fetched copy", () => {
+    const mld = new MessageListData({
+        excludes_muted_topics: false,
+        filter: new Filter([]),
+    });
+
+    // With only the local echo in the list, the new id leaves the
+    // order as is, so there is nothing to rerender.
+    mld.add_messages(make_msgs([10, 10.01]), true);
+    mld.get(10.01).id = 13;
+    assert.equal(mld.change_message_id(10.01, 13), false);
+    assert_contents(mld, [10, 13]);
+
+    // The order is also unchanged here, but dropping the fetched copy
+    // requires a rerender.
+    mld.clear();
+    mld.add_messages(make_msgs([10, 10.01, 13]), true);
+    const local_echo = mld.get(10.01);
+    local_echo.id = 13;
+    assert.equal(mld.change_message_id(10.01, 13), true);
+    assert_contents(mld, [10, 13]);
+    assert.equal(mld.get(13), local_echo);
+    assert.equal(mld.last(), local_echo);
+    assert.equal(mld.last_including_muted(), local_echo);
+});
+
+run_test("replace_message", () => {
+    const mld = new MessageListData({
+        excludes_muted_topics: false,
+        filter: new Filter([]),
+    });
+    const [other, fetched] = make_msgs([10, 13]);
+    fetched.match_subject = "highlighted topic";
+    fetched.match_content = "highlighted content";
+    mld.add_messages([other, fetched], true);
+
+    const [missing, replacement] = make_msgs([12, 13]);
+    assert.equal(mld.replace_message(missing), false);
+    assert.equal(mld.replace_message(other), false);
+
+    assert.equal(mld.replace_message(replacement), true);
+    assert.equal(mld.get(13), replacement);
+    assert.equal(mld.last(), replacement);
+    assert.equal(mld.last_including_muted(), replacement);
+    assert.equal(replacement.match_subject, "highlighted topic");
+    assert.equal(replacement.match_content, "highlighted content");
+    assert.deepEqual(mld.all_messages_after_mute_filtering(), [other, replacement]);
+});
+
 run_test("muting", () => {
     const dm_filter = new Filter([{operator: "dm", operand: [1]}]);
     let mld = new MessageListData({
```

#### Recent Merged Pull Requests:
- **PR #41147** (2026-12-24): [ai] message_send: Fix the wait period in bot owner notification comments. (@amanagr)
- **PR #41137** (2026-12-24): [ai] Cover more AI agents in the outside PR guidance and check. (@amanagr)
- **PR #41133** (2026-12-24): [ai] message_send: Send rate-limited bot owner notifications only once. (@amanagr)
- **PR #41132** (2026-12-25): [ai] decorator: Tell bot owners when a bot uses the wrong server URL. (@amanagr)
- **PR #41130** (2026-12-24): [ai] modals: Fix Escape closing both the user card and the modal. (@amanagr)
- **PR #41129** (2026-12-25): [ai] echo: Fix duplicate copy of a just-sent message. (@amanagr)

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

## X. message_edit, message_delete: Fix time limits under client clock skew.

**RULE**:
When implementing operations in `web/src/echo.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zulip/zulip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b49387ab`: message_edit, message_delete: Fix time limits under client clock skew.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `web/src/echo.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
import * as server_time from "./server_time.ts";
        timestamp: server_time.now(),
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        timestamp: Date.now() / 1000,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b49387ab` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
