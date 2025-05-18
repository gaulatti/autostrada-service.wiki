# Data Model and Schema Documentation

This document provides comprehensive information about the database schema, data models, and entity relationships in the Autostrada platform.

## Overview

Autostrada uses a PostgreSQL database to store all application data, including user information, teams, projects, targets, scans, and performance metrics. The schema is designed to optimize both read and write operations while maintaining data integrity through foreign key relationships.

## Entity Relationship Diagram

```mermaid
flowchart LR
    USERS[Users]
    TEAMS[Teams]
    PROJECTS[Projects]
    TARGETS[Targets]
    TEAM_MEMBERS[TeamMembers]
    PROJECT_USERS[ProjectUsers]
    SCANS[Scans]
    METRICS[Metrics]
    RECOMMENDATIONS[Recommendations]

    USERS --> TEAMS
    USERS --> PROJECTS
    USERS --> TARGETS

    TEAMS --> TEAM_MEMBERS
    TEAM_MEMBERS --> TEAMS

    TEAMS --> PROJECTS
    PROJECTS --> TARGETS

    PROJECTS --> PROJECT_USERS
    PROJECT_USERS --> PROJECTS

    TARGETS --> SCANS
    SCANS --> TARGETS

    SCANS --> METRICS
    METRICS --> SCANS

    METRICS --> RECOMMENDATIONS
    RECOMMENDATIONS --> METRICS
```

## Tables and Schemas

### Users

Stores user account information.

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  cognito_id VARCHAR(255) NOT NULL UNIQUE,
  email VARCHAR(255) NOT NULL UNIQUE,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  avatar_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  last_login_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX users_cognito_id_idx ON users(cognito_id);
CREATE INDEX users_email_idx ON users(email);
```

### Teams

Represents organizations or groups that own projects.

```sql
CREATE TABLE teams (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name VARCHAR(100) NOT NULL,
  slug VARCHAR(100) NOT NULL UNIQUE,
  owner_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX teams_owner_id_idx ON teams(owner_id);
CREATE INDEX teams_slug_idx ON teams(slug);
```

### TeamMembers

Manages the many-to-many relationship between users and teams.

```sql
CREATE TABLE team_members (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  team_id UUID NOT NULL REFERENCES teams(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role VARCHAR(50) NOT NULL DEFAULT 'member', -- 'owner', 'admin', 'member'
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  UNIQUE(team_id, user_id)
);

CREATE INDEX team_members_team_id_idx ON team_members(team_id);
CREATE INDEX team_members_user_id_idx ON team_members(user_id);
```

### Projects

Contains projects that group related website targets.

```sql
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  team_id UUID NOT NULL REFERENCES teams(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL,
  slug VARCHAR(100) NOT NULL,
  description TEXT,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  UNIQUE(team_id, slug)
);

CREATE INDEX projects_team_id_idx ON projects(team_id);
CREATE INDEX projects_slug_idx ON projects(slug);
```

### ProjectUsers

Manages project-specific permissions.

```sql
CREATE TABLE project_users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role VARCHAR(50) NOT NULL DEFAULT 'viewer', -- 'admin', 'editor', 'viewer'
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  UNIQUE(project_id, user_id)
);

CREATE INDEX project_users_project_id_idx ON project_users(project_id);
CREATE INDEX project_users_user_id_idx ON project_users(user_id);
```

### Targets

Stores website targets to be scanned.

```sql
CREATE TABLE targets (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  url VARCHAR(2048) NOT NULL,
  name VARCHAR(100) NOT NULL,
  slug VARCHAR(100) NOT NULL,
  status VARCHAR(50) NOT NULL DEFAULT 'active', -- 'active', 'archived'
  scan_schedule JSONB, -- frequency, time of day, timezone
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  last_scan_at TIMESTAMP WITH TIME ZONE,
  UNIQUE(project_id, slug)
);

CREATE INDEX targets_project_id_idx ON targets(project_id);
CREATE INDEX targets_url_idx ON targets(url);
CREATE INDEX targets_status_idx ON targets(status);
```

### TargetTags

Tags for categorizing targets.

```sql
CREATE TABLE target_tags (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  target_id UUID NOT NULL REFERENCES targets(id) ON DELETE CASCADE,
  name VARCHAR(50) NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  UNIQUE(target_id, name)
);

CREATE INDEX target_tags_target_id_idx ON target_tags(target_id);
```

### Scans

Records of performance scans.

```sql
CREATE TABLE scans (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  target_id UUID NOT NULL REFERENCES targets(id) ON DELETE CASCADE,
  status VARCHAR(50) NOT NULL DEFAULT 'pending', -- 'pending', 'running', 'processing', 'completed', 'failed', 'partial_success'
  scheduled_at TIMESTAMP WITH TIME ZONE NOT NULL,
  started_at TIMESTAMP WITH TIME ZONE,
  completed_at TIMESTAMP WITH TIME ZONE,
  error_message TEXT,
  report_urls JSONB, -- URLs to raw and processed reports in S3
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX scans_target_id_idx ON scans(target_id);
CREATE INDEX scans_status_idx ON scans(status);
CREATE INDEX scans_scheduled_at_idx ON scans(scheduled_at);
```

### Metrics

Detailed performance metrics from scans.

```sql
CREATE TABLE metrics (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  scan_id UUID NOT NULL REFERENCES scans(id) ON DELETE CASCADE,
  strategy VARCHAR(50) NOT NULL, -- 'mobile', 'desktop'
  performance_score DECIMAL(5,2),
  accessibility_score DECIMAL(5,2),
  best_practices_score DECIMAL(5,2),
  seo_score DECIMAL(5,2),
  pwa_score DECIMAL(5,2),
  first_contentful_paint DECIMAL(10,2),
  speed_index DECIMAL(10,2),
  largest_contentful_paint DECIMAL(10,2),
  time_to_interactive DECIMAL(10,2),
  total_blocking_time DECIMAL(10,2),
  cumulative_layout_shift DECIMAL(10,5),
  server_response_time DECIMAL(10,2),
  first_cpu_idle DECIMAL(10,2),
  estimated_input_latency DECIMAL(10,2),
  time_to_first_byte DECIMAL(10,2),
  render_blocking_resources INTEGER,
  unused_css_rules INTEGER,
  unused_javascript INTEGER,
  modern_image_formats BOOLEAN,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX metrics_scan_id_idx ON metrics(scan_id);
CREATE INDEX metrics_strategy_idx ON metrics(strategy);
CREATE INDEX metrics_performance_score_idx ON metrics(performance_score);
```

### Recommendations

Performance improvement recommendations.

```sql
CREATE TABLE recommendations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  scan_id UUID NOT NULL REFERENCES scans(id) ON DELETE CASCADE,
  category VARCHAR(50) NOT NULL, -- 'performance', 'accessibility', 'best-practices', 'seo', 'pwa'
  impact VARCHAR(50) NOT NULL, -- 'high', 'medium', 'low'
  title VARCHAR(255) NOT NULL,
  description TEXT NOT NULL,
  audit_id VARCHAR(100) NOT NULL, -- Lighthouse audit ID
  details JSONB, -- Additional audit details
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX recommendations_scan_id_idx ON recommendations(scan_id);
CREATE INDEX recommendations_category_idx ON recommendations(category);
CREATE INDEX recommendations_impact_idx ON recommendations(impact);
```

### FeatureFlags

Controls feature availability.

```sql
CREATE TABLE feature_flags (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name VARCHAR(100) NOT NULL UNIQUE,
  description TEXT,
  enabled BOOLEAN NOT NULL DEFAULT false,
  percentage INTEGER, -- percentage of users who see the feature (0-100)
  target_audience JSONB, -- specific teams, projects, or users who see the feature
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX feature_flags_name_idx ON feature_flags(name);
CREATE INDEX feature_flags_enabled_idx ON feature_flags(enabled);
```

## Data Models

The application uses TypeORM entities that map to the database tables. Here are the key model classes:

### User

```typescript
@Entity('users')
export class User {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ unique: true })
  cognitoId: string;

  @Column({ unique: true })
  email: string;

  @Column({ nullable: true })
  firstName: string;

  @Column({ nullable: true })
  lastName: string;

  @Column({ nullable: true })
  avatarUrl: string;

  @Column({ type: 'timestamp with time zone', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp with time zone', default: () => 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  @Column({ type: 'timestamp with time zone', nullable: true })
  lastLoginAt: Date;

  @OneToMany(() => TeamMember, teamMember => teamMember.user)
  teamMembers: TeamMember[];

  @OneToMany(() => ProjectUser, projectUser => projectUser.user)
  projectUsers: ProjectUser[];
}
```

### Team

```typescript
@Entity('teams')
export class Team {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  name: string;

  @Column({ unique: true })
  slug: string;

  @Column()
  ownerId: string;

  @ManyToOne(() => User)
  @JoinColumn({ name: 'owner_id' })
  owner: User;

  @Column({ type: 'timestamp with time zone', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp with time zone', default: () => 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  @OneToMany(() => TeamMember, teamMember => teamMember.team)
  members: TeamMember[];

  @OneToMany(() => Project, project => project.team)
  projects: Project[];
}
```

### Project

```typescript
@Entity('projects')
export class Project {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  teamId: string;

  @ManyToOne(() => Team, team => team.projects)
  @JoinColumn({ name: 'team_id' })
  team: Team;

  @Column()
  name: string;

  @Column()
  slug: string;

  @Column({ type: 'text', nullable: true })
  description: string;

  @Column({ type: 'timestamp with time zone', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp with time zone', default: () => 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  @OneToMany(() => Target, target => target.project)
  targets: Target[];

  @OneToMany(() => ProjectUser, projectUser => projectUser.project)
  users: ProjectUser[];
}
```

### Target

```typescript
@Entity('targets')
export class Target {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  projectId: string;

  @ManyToOne(() => Project, project => project.targets)
  @JoinColumn({ name: 'project_id' })
  project: Project;

  @Column()
  url: string;

  @Column()
  name: string;

  @Column()
  slug: string;

  @Column({ default: 'active' })
  status: string;

  @Column({ type: 'jsonb', nullable: true })
  scanSchedule: {
    frequency: string;
    timeOfDay: string;
    timezone: string;
  };

  @Column({ type: 'timestamp with time zone', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp with time zone', default: () => 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  @Column({ type: 'timestamp with time zone', nullable: true })
  lastScanAt: Date;

  @OneToMany(() => Scan, scan => scan.target)
  scans: Scan[];

  @OneToMany(() => TargetTag, tag => tag.target)
  tags: TargetTag[];
}
```

### Scan

```typescript
@Entity('scans')
export class Scan {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  targetId: string;

  @ManyToOne(() => Target, target => target.scans)
  @JoinColumn({ name: 'target_id' })
  target: Target;

  @Column({ default: 'pending' })
  status: string;

  @Column({ type: 'timestamp with time zone' })
  scheduledAt: Date;

  @Column({ type: 'timestamp with time zone', nullable: true })
  startedAt: Date;

  @Column({ type: 'timestamp with time zone', nullable: true })
  completedAt: Date;

  @Column({ type: 'text', nullable: true })
  errorMessage: string;

  @Column({ type: 'jsonb', nullable: true })
  reportUrls: {
    mobile?: {
      raw: string;
      processed: string;
    };
    desktop?: {
      raw: string;
      processed: string;
    };
    merged?: string;
  };

  @Column({ type: 'timestamp with time zone', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp with time zone', default: () => 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  @OneToMany(() => Metric, metric => metric.scan)
  metrics: Metric[];

  @OneToMany(() => Recommendation, recommendation => recommendation.scan)
  recommendations: Recommendation[];
}
```

## Data Access Layer

Autostrada uses the repository pattern to encapsulate data access logic. Each entity has a corresponding repository class that provides methods for interacting with the database:

```typescript
@Injectable()
export class ScansRepository {
  constructor(
    @InjectRepository(Scan)
    private readonly scansRepository: Repository<Scan>,
  ) {}

  async findById(id: string): Promise<Scan> {
    return this.scansRepository.findOne({
      where: { id },
      relations: ['metrics', 'recommendations'],
    });
  }

  async findByTargetId(targetId: string, options: FindManyOptions<Scan> = {}): Promise<Scan[]> {
    return this.scansRepository.find({
      where: { targetId },
      ...options,
    });
  }

  async create(scanData: Partial<Scan>): Promise<Scan> {
    const scan = this.scansRepository.create(scanData);
    return this.scansRepository.save(scan);
  }

  async update(id: string, scanData: Partial<Scan>): Promise<Scan> {
    await this.scansRepository.update(id, scanData);
    return this.findById(id);
  }

  async getLatestForTarget(targetId: string): Promise<Scan | null> {
    return this.scansRepository.findOne({
      where: { targetId, status: 'completed' },
      order: { completedAt: 'DESC' },
      relations: ['metrics'],
    });
  }

  async getScheduledScans(): Promise<Scan[]> {
    const now = new Date();
    return this.scansRepository.find({
      where: {
        status: 'pending',
        scheduledAt: LessThanOrEqual(now),
      },
      order: { scheduledAt: 'ASC' },
      take: 100,
    });
  }
}
```

## Database Migrations

Autostrada uses Sequelize migrations for database schema changes. Migrations are stored in the `/migrations` directory and follow a naming convention of `YYYYMMDDHHMMSS-description.js`.

Example migration:

```javascript
// 20250323015942-initial_model.js
'use strict';

module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.createTable('users', {
      id: {
        type: Sequelize.UUID,
        defaultValue: Sequelize.UUIDV4,
        primaryKey: true,
      },
      cognito_id: {
        type: Sequelize.STRING(255),
        allowNull: false,
        unique: true,
      },
      email: {
        type: Sequelize.STRING(255),
        allowNull: false,
        unique: true,
      },
      first_name: {
        type: Sequelize.STRING(100),
        allowNull: true,
      },
      last_name: {
        type: Sequelize.STRING(100),
        allowNull: true,
      },
      avatar_url: {
        type: Sequelize.TEXT,
        allowNull: true,
      },
      created_at: {
        type: Sequelize.DATE,
        allowNull: false,
        defaultValue: Sequelize.literal('CURRENT_TIMESTAMP'),
      },
      updated_at: {
        type: Sequelize.DATE,
        allowNull: false,
        defaultValue: Sequelize.literal('CURRENT_TIMESTAMP'),
      },
      last_login_at: {
        type: Sequelize.DATE,
        allowNull: true,
      },
    });

    await queryInterface.addIndex('users', ['cognito_id']);
    await queryInterface.addIndex('users', ['email']);
  },

  down: async (queryInterface, Sequelize) => {
    await queryInterface.dropTable('users');
  },
};
```

## Data Modeling Best Practices

When working with the Autostrada data model, follow these best practices:

1. **Use UUIDs for all primary keys**: This helps with distributed systems and avoids exposing sequential IDs.

2. **Include timestamps on all entities**: Every table should have `created_at` and `updated_at` columns.

3. **Use appropriate indexes**: Add indexes for columns used in WHERE clauses, JOIN conditions, and ORDER BY clauses.

4. **Soft delete when appropriate**: For data that should be preserved for historical purposes, use a `deleted_at` timestamp rather than removing the record.

5. **Follow naming conventions**:
   - Table names: plural, snake_case (e.g., `team_members`)
   - Column names: singular, snake_case (e.g., `first_name`)
   - Entity classes: singular, PascalCase (e.g., `TeamMember`)
   - Repository classes: plural, PascalCase (e.g., `TeamMembersRepository`)

6. **Use foreign key constraints**: Maintain referential integrity with appropriate ON DELETE actions.

7. **Validate data at the application level**: Use DTOs with class-validator to ensure data integrity.

## Performance Considerations

The database schema is designed with performance in mind:

1. **Denormalization when necessary**: Performance-critical queries might benefit from some denormalization, such as storing the last scan timestamp directly on the target.

2. **Appropriate data types**: Using the most appropriate data type for each column (e.g., JSONB for structured data, UUID for identifiers).

3. **Partitioning**: For tables that grow large (like `scans` and `metrics`), consider implementing table partitioning by date.

4. **Index optimization**: Regularly analyze query performance and adjust indexes accordingly.

5. **Connection pooling**: The application uses connection pooling to efficiently manage database connections.

## Data Validation

Autostrada implements several layers of data validation:

1. **Database constraints**: Primary keys, foreign keys, unique constraints, and NOT NULL constraints.

2. **DTO validation**: Input data is validated using class-validator decorators.

3. **Business logic validation**: Additional validation logic in service classes.

Example DTO with validation:

```typescript
import { IsUUID, IsUrl, IsString, IsOptional, IsEnum, ValidateNested } from 'class-validator';
import { Type } from 'class-transformer';

export class ScanScheduleDto {
  @IsEnum(['hourly', 'daily', 'weekly', 'monthly'])
  frequency: string;

  @IsString()
  timeOfDay: string;

  @IsString()
  timezone: string;
}

export class CreateTargetDto {
  @IsUUID()
  projectId: string;

  @IsUrl()
  url: string;

  @IsString()
  name: string;

  @IsOptional()
  @ValidateNested()
  @Type(() => ScanScheduleDto)
  scanSchedule?: ScanScheduleDto;

  @IsOptional()
  @IsString({ each: true })
  tags?: string[];
}
```
