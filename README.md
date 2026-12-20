# Odoo 20 Migration Notes

What breaks when you port custom modules from Odoo 17, 18 and 19 to **Odoo 20**, and what to write instead.

Each change shows the old code, the new code and a one-line explanation. Newest changes first.

> 📄 **Want it on one page?** Download the free [Odoo 17 → 20 Breaking Changes Cheat Sheet (PDF)](https://ezyera.gumroad.com/l/odoo-breaking-changes).

---

## Contents

- 📘 Deep dive: [ir.access in Odoo 20: rewriting your security files](ir-access.md)
- 🔍 [Security Risk Auditor](https://apps.odoo.com/apps/modules/20.0/ezyera_security_auditor) (free Odoo 20 app): finds risky ir.access lines and shows who can see what
- 🛡️ [Odoo 20 Security Migration Pack](https://ezyera.gumroad.com/l/odoo20-security-pack): converter script with risk report, 15 ir.access patterns, test checklist ($9)

- [Odoo 20 (from 19)](#odoo-20-from-19)
- [Odoo 19 (from 18)](#odoo-19-from-18)
- [Odoo 18 (from 17)](#odoo-18-from-17)
- [Odoo 17 (from 16)](#odoo-17-from-16)
- [Porting checklist](#porting-checklist)

---

## Odoo 20 (from 19)

### 1. Access rights and record rules are merged into `ir.access`

`ir.model.access` and `ir.rule` become a single model, `ir.access`. Each line has a model, an operation, an optional group and an optional domain.

**Before (up to 19)** — `security/ir.model.access.csv` plus a record rule in XML:

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_vehicle_service_user,vehicle.service user,model_vehicle_service,group_service_user,1,1,1,0
```

```xml
<record id="rule_vehicle_service_own" model="ir.rule">
    <field name="name">Own services only</field>
    <field name="model_id" ref="model_vehicle_service"/>
    <field name="domain_force">[('user_id', '=', user.id)]</field>
    <field name="groups" eval="[(4, ref('group_service_user'))]"/>
</record>
```

**After (20)** — one file, `security/ir.access.csv`. The same access as above becomes:

```csv
id,name,model_id,group_id/id,operation,domain
access_vehicle_service_user_own,Own services only,vehicle.service,my_module.group_service_user,cru,"[('user_id', '=', user.id)]"
```

- `model_id` is the model name, `group_id/id` the group's XML ID.
- `operation` is letters: `c` create, `r` read, `u` write, `d` unlink (for example `crud`, `ru`).
- An empty `domain` means all records.

**You don't have to write it by hand:** `odoo-bin upgrade_code` runs a dedicated script (`19.4-00-ir-access.py`) that generates `ir.access.csv` from your old CSV and rules. Global rules become group-less lines; group rules are paired with the access lines of the same or implied groups. It logs a **WARNING** for cases it only partly handles (for example an access line in one group combined with domain rules in another, which used to give access to all records). Read every warning and fix those by hand.

Rules to remember:

- A line **with** a group grants access to that group.
- A line **without** a group restricts access for everyone.
- Restrictions take priority over permissions.
- Domains can use `user`, `time`, `company_id` and `company_ids`.

### 2. Binary fields return a `BinaryValue`

```python
# Before
data = base64.b64decode(record.attachment_file)

# After (20)
data = record.attachment_file.content          # raw bytes
b64 = record.attachment_file.to_base64()        # if you still need base64
```

Assign raw data with `BinaryBytes`. `read()` still returns base64, so RPC clients are not affected.

### 3. Typed config parameters

```python
# Before
limit = int(self.env['ir.config_parameter'].sudo().get_param('my_module.limit', 10))

# After (20)
limit = self.env['ir.config_parameter'].sudo().get_int('my_module.limit', 10)
```

Also available: `get_bool`, `get_float`, `get_str`, and matching `set_*` methods. `get_param` no longer exists in Odoo 20, so old calls fail. A stored `0` is a valid value; the default is used only when the value is missing or invalid.

### 4. XML-RPC and JSON-RPC are deprecated

The `/xmlrpc`, `/xmlrpc/2` and `/jsonrpc` endpoints are deprecated and scheduled for removal. Move external integrations to the JSON-2 API now, before they stop working.

### 5. `request` inside model code

```python
# Before
from odoo.http import request
website = request.website

# After (20)
website = self.env.website
```

### 6. `_init_column` and `_table_has_rows`

Deprecated. Use `Field.init_storage` instead.

### 7. Server requirements

Python **3.12–3.14** and PostgreSQL **16 or newer**.

### 8. Let the tool do the boring part first

```bash
./odoo-bin upgrade_code --addons-path=/path/to/your/addons
```

It rewrites much of your source automatically. Review the diff, then fix what it can't (usually security and integrations).

---

## Odoo 19 (from 18)

### SQL constraints become model attributes

```python
# Before
_sql_constraints = [
    ('code_unique', 'unique(code)', 'Code must be unique.'),
]

# After (19+)
_code_unique = models.Constraint('unique(code)', 'Code must be unique.')
```

`models.Index` and `models.UniqueIndex` work the same way for indexes.

### Build domains with the Domain API

```python
# Before
domain = [('state', '=', 'draft')] + extra_domain

# After (19+)
from odoo.fields import Domain
domain = Domain('state', '=', 'draft') & Domain(extra_domain)
```

Concatenating lists can silently change the meaning of a domain (and is a security risk when part of it comes from user input).

### Other 19 changes

| Old | New |
|---|---|
| `read_group()` in Python code | `_read_group()` or `formatted_read_group()` |
| `odoo.osv.expression` | `Domain` API |
| `self._cr`, `self._uid`, `self._context` | `self.env.cr`, `self.env.uid`, `self.env.context` |
| `res.groups` `category_id` | Groups organised through privileges (`res.groups.privilege`) |

---

## Odoo 18 (from 17)

```xml
<!-- Before -->
<tree string="Services">...</tree>
<div class="oe_chatter">
    <field name="message_follower_ids"/>
    <field name="message_ids"/>
</div>

<!-- After (18+) -->
<list string="Services">...</list>
<chatter/>
```

| Old | New |
|---|---|
| `view_mode='tree,form'` | `view_mode='list,form'` |
| Kanban `t-name="kanban-box"` | `t-name="card"` |
| `group_operator='sum'` | `aggregator='sum'` |
| `self.user_has_groups('x.y')` | `self.env.user.has_group('x.y')` |
| `check_access_rights()` + `check_access_rule()` | `check_access('write')` or `has_access('write')` |
| `ir.cron` `numbercall` / `doall` | Removed; batch with `_commit_progress()` |

---

## Odoo 17 (from 16)

```xml
<!-- Before -->
<field name="partner_id" attrs="{'invisible': [('state', '!=', 'draft')]}"/>

<!-- After (17+) -->
<field name="partner_id" invisible="state != 'draft'"/>
```

```python
# Before
def name_get(self):
    return [(r.id, f"{r.code} - {r.name}") for r in self]

# After (17+)
@api.depends('code', 'name')
def _compute_display_name(self):
    for r in self:
        r.display_name = f"{r.code} - {r.name}"
```

```python
# Before
@api.model
def create(self, vals):
    ...

# After (17+)
@api.model_create_multi
def create(self, vals_list):
    for vals in vals_list:
        ...
    return super().create(vals_list)
```

| Old | New |
|---|---|
| `states=` on Python fields | `readonly=`/`invisible=` expressions in the view |
| Hide a list column with `invisible` | `column_invisible="..."` |
| Legacy JS widgets | OWL components in ES modules (`/** @odoo-module */`) |

---

## Porting checklist

- [ ] Run `odoo-bin upgrade_code`, then rewrite security into `ir.access.csv`
- [ ] Search your modules for `attrs=`, `states=`, `<tree`, `group_operator`, `name_get`, `user_has_groups`, `_sql_constraints`, `read_group(`, `get_param(`
- [ ] Bump the manifest version (e.g. `20.0.1.0.0`) and fix renamed or merged `depends`
- [ ] Install on an empty database first, then on a copy of production
- [ ] Run your tests with `--test-enable` and read every `DeprecationWarning`
- [ ] Click through every custom view: list, form, kanban, search, plus reports
- [ ] Test security as a normal user, not admin

---

## Disclaimer

Always confirm against the official Odoo developer documentation and the source of your target version; minor releases can differ. Corrections are welcome: open an issue or a pull request.

Not affiliated with Odoo S.A. Odoo is a trademark of Odoo S.A.

## More from EzyEra

- 📄 [Free: Odoo 17 → 20 Breaking Changes Cheat Sheet](https://ezyera.gumroad.com/l/odoo-breaking-changes)
- 🎯 [Odoo Developer Interview Kit: 150 questions with answers (v17–v20)](https://ezyera.gumroad.com/l/odoo-interview-kit)

⭐ If these notes saved you time, star the repo so other Odoo developers can find it.
