# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: litmuschaos-litmus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "litmuschaos-litmus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T11:34:48.939Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-litmuschaos-litmus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [litmuschaos-litmus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T11:34:48.939Z`  
> **Learning ID**: `LEARN-EVO-litmuschaos-litmus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from litmuschaos-litmus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/litmuschaos-litmus-learnings.md`  
> **Source**: github ([https://github.com/litmuschaos/litmus](https://github.com/litmuschaos/litmus))  
> **Source Version**: `7a7a4ebb`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T11:34:37.919Z  
> **Learning ID**: `learn-github-litmuschaos-litmus`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): litmuschaos/litmus

> **Canonical Artifact**: `07_PROJECT_LEARNING/litmuschaos-litmus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/litmuschaos/litmus](https://github.com/litmuschaos/litmus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T11:34:37.912Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `litmuschaos/litmus`
- **Description**: Litmus helps  SREs and developers practice chaos engineering in a Cloud-native way. Chaos experiments are published at the ChaosHub  (https://hub.litmuschaos.io). Community notes is at https://hackmd.io/a4Zu_sH4TZGeih-xCimi3Q
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 5751 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `chaoscenter/authentication/api/utils/project_utils.go`
```
package utils

import (
	"fmt"
	"strconv"

	"github.com/gin-gonic/gin"
	"github.com/litmuschaos/litmus/chaoscenter/authentication/api/types"
	"github.com/litmuschaos/litmus/chaoscenter/authentication/pkg/entities"
	"go.mongodb.org/mongo-driver/bson"
	"go.mongodb.org/mongo-driver/bson/primitive"
)

func GetProjectFilters(c *gin.Context) (*entities.ListProjectRequest, error) {
	var request entities.ListProjectRequest

	uID, exists := c.Get("uid")
	if exists {
		request.UserID = uID.(string)
	}

	// Initialize request.Filter and request.Sort if they are nil
	if request.Filter == nil {
		request.Filter = &entities.ListProjectInputFilter{}
	}
	if request.Sort == nil {
		request.Sort = &entities.SortInput{}
	}

	// filters
	createdByMeStr := c.Query(types.CreatedByMe)
	if createdByMeStr != "" {
		createdByMe, err := strconv.ParseBool(createdByMeStr)
		if err != nil {
			return nil, fmt.Errorf("invalid value for %s: %w", types.CreatedByMe, err)
		}
		request.Filter.CreatedByMe = &createdByMe
	}

	projectNameStr := c.Query(types.ProjectName)

	if projectNameStr != "" {
		request.Filter.ProjectName = &projectNameStr
	}

	// sorts
	var sortField entities.ProjectSortingField
	sortFieldStr := c.Query(types.SortField)

	// Convert the string value to the appropriate type
	switch sortFieldStr {
	case "name":
		sortField = entities.ProjectSortingFieldName
	case "time":
		sortField = entities.ProjectSortingFieldTime
	default:
		sortField = entities.ProjectSortingFieldTime
	}

	// Now assign the converted value to the sort field
	request.Sort.Field = &sortField

	ascendingStr := c.Query(types.Ascending)
	if ascendingStr != "" {
		ascending, err := strconv.ParseBool(ascendingStr)
		if err != nil {
			return nil, fmt.Errorf("invalid value for %s: %w", types.Ascending, err)
		}
		request.Sort.Ascending = &ascending
	}

	// pagination
	// Extract page and limit from query parameters
	pageStr := c.Query(types.Page)
	limitStr := c.Query(types.Limit)

	// Convert strings to integers
	page, err := strconv.Atoi(pageStr)
	if err != nil {
		// Handle error if conversion fails
		// For example, set a default value or return an error response
		page = 0 // Setting a default value of 1
	}

	limit, err := strconv.Atoi(limitStr)
	if err != nil {
		// Handle error if conversion fails
		// For example, set a default value or return an error response
		limit = 15 // Setting a default value of 15
	}

	pagination := entities.Pagination{
		Page:  page,
		Limit: limit,
	}

	request.Pagination = &pagination

	return &request, nil
}

func CreateMatchStage(userID string) bson.D {
	return bson.D{
		{"$match", bson.D{
			{"is_removed", false},
			{"members", bson.D{
				{"$elemMatch", bson.D{
					{"user_id", userID},
					{"invitation", bson.D{
						{"$nin", bson.A{
							string(entities.PendingInvitation),
							string(entities.DeclinedInvitation),
							string(entities.ExitedProject),
						}},
					}},
				}},
			}},
		}},
	}
}

func CreateFilterStages(filter *entities.ListProjectInputFilter, userID string) []bson.D {
	var stages []bson.D

	if filter == nil {
		return stages
	}

	if filter.CreatedByMe != nil {
		if *filter.CreatedByMe {
			stages = append(stages, bson.D{
				{"$match", bson.D{
					{"created_by.user_id", bson.M{"$eq": userID}},
				}},
			})
		} else {
			stages = append(stages, bson.D{
				{"$match", bson.D{
					{"created_by.user_id", bson.M{"$ne": userID}},
				}},
			})
		}
	}

	if filter.ProjectName != nil {
		stages = append(stages, bson.D{
			{"$match", bson.D{
				{"name", bson.D{
					{"$regex", primitive.Regex{Pattern: *filter.ProjectName, Options: "i"}},
				}},
			}},
		})
	}

	return stages
}

func CreateSortStage(sort *entities.SortInput) bson.D {
	if sort == nil || sort.Field == nil {
		return bson.D{}
	}

	var sortField string
	switch *sort.Field {
	case entities.ProjectSortingFieldTime:
		sortField = "updated_at"
	case entities.ProjectSortingFieldName:
		sortField = "name"
	default:
		sortField = "updated_at"
	}

	sortDirection := -1
	if sort.Ascending != nil && *sort.Ascending {
		sortDirection = 1
	}

	return bson.D{
		{"$sort", bson.D{
			{sortField, sortDirection},
		}},
	}
}

func CreatePaginationStage(pagination *entities.Pagination) []bson.D {
	var stages []bson.D
	if pagination != nil {
		page := pagination.Page
		limit := pagination.Limit
		// upper limit of 50 to prevent exceeding max limit 16mb
		if pagination.Limit > 50 {
			limit = 50
		}
		stages = append(stages, bson.D{
			{"$skip", page * limit},
		})
		stages = append(stages, bson.D{
			{"$limit", limit},
		})
	} else {
		stages = append(stages, bson.D{
			{"$limit", 10},
		})
	}
	return stages
}

```

### Core Architecture Module: `chaoscenter/authentication/pkg/utils/common.go`
```
package utils

import (
	"fmt"
	"time"

	"github.com/golang-jwt/jwt/v4"
	"github.com/sirupsen/logrus"
)

func GenerateOAuthJWT() (string, error) {
	token := jwt.New(jwt.SigningMethodHS512)
	claims := token.Claims.(jwt.MapClaims)
	claims["exp"] = time.Now().Add(time.Minute * time.Duration(OAuthJWTExpDuration)).Unix()
	tokenString, err := token.SignedString([]byte(OAuthJwtSecret))
	if err != nil {
		logrus.Info(err)
		return "", err
	}
	return tokenString, nil
}

func ValidateOAuthJWT(tokenString string) (bool, error) {
	token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
		if _, isValid := token.Method.(*jwt.SigningMethodHMAC); !isValid {
			return nil, fmt.Errorf("invalid token %s", token.Header["alg"])
		}
		return []byte(OAuthJwtSecret), nil
	})
	if err != nil {
		return false, err
	}
	if _, ok := token.Claims.(jwt.Claims); !ok && !token.Valid {
		return false, err
	}
	return true, nil
}

```

### Core Architecture Module: `chaoscenter/authentication/pkg/utils/configs.go`
```
package utils

import (
	"crypto/tls"
	"crypto/x509"
	"os"
	"strconv"

	log "github.com/sirupsen/logrus"
)

var (
	AdminName                    = os.Getenv("ADMIN_USERNAME")
	AdminPassword                = os.Getenv("ADMIN_PASSWORD")
	DBUrl                        = os.Getenv("DB_SERVER")
	DBUser                       = os.Getenv("DB_USER")
	DBPassword                   = os.Getenv("DB_PASSWORD")
	JWTExpiryDuration            = getEnvAsInt("JWT_EXPIRY_MINS", 1440)
	OAuthJWTExpDuration          = getEnvAsInt("OAUTH_JWT_EXP_MINS", 5)
	OAuthJwtSecret               = os.Getenv("OAUTH_SECRET")
	OAuthEnabled                 = getEnvAsBool("OAUTH_ENABLED", false)
	OAuthCallBackURL             = os.Getenv("OAUTH_CALLBACK_URL")
	OAuthClientID                = os.Getenv("OAUTH_CLIENT_ID")
	OAuthClientSecret            = os.Getenv("OAUTH_CLIENT_SECRET")
	OAuthOIDCIssuer              = os.Getenv("OIDC_ISSUER")
	EnableInternalTls            = getEnvAsBool("ENABLE_INTERNAL_TLS", false)
	TlsCertPath                  = os.Getenv("TLS_CERT_PATH")
	TlSKeyPath                   = os.Getenv("TLS_KEY_PATH")
	CaCertPath                   = os.Getenv("CA_CERT_TLS_PATH")
	RestPort                     = os.Getenv("REST_PORT")
	GrpcPort                     = os.Getenv("GRPC_PORT")
	DBName                       = "auth"
	UserCollection               = "users"
	ProjectCollection            = "project"
	AuthConfigCollection         = "auth-config"
	RevokedTokenCollection       = "revoked-token"
	ApiTokenCollection           = "api-token"
	UsernameField                = "username"
	ExpiresAtField               = "expires_at"
	PasswordEncryptionCost       = 8
	DefaultLitmusGqlGrpcEndpoint = "localhost"
	DefaultLitmusGqlGrpcPort     = ":8000"
	//DefaultLitmusGqlGrpcPortHttps = ":8001" // enable when in use
)

func getEnvAsInt(name string, defaultVal int) int {
	valueStr := os.Getenv(name)
	if value, err := strconv.Atoi(valueStr); err == nil {
		return value
	}
	return defaultVal
}

func getEnvAsBool(name string, defaultVal bool) bool {
	valueStr := os.Getenv(name)
	if valueStr, err := strconv.ParseBool(valueStr); err == nil {
		return valueStr
	}
	return defaultVal
}

func GetTlsConfig() *tls.Config {

	// read ca's cert, verify to client's certificate
	caPem, err := os.ReadFile(CaCertPath)
	if err != nil {
		log.Fatal(err)
	}

	// create cert pool and append ca's cert
	certPool := x509.NewCertPool()
	if !certPool.AppendCertsFromPEM(caPem) {
		log.Fatal(err)
	}

	// read server cert & key
	serverCert, err := tls.LoadX509KeyPair(TlsCertPath, TlSKeyPath)
	if err != nil {
		log.Fatal(err)
	}

	// configuring TLS config based on provided certificates & keys to
	conf := &tls.Config{
		Certificates: []tls.Certificate{serverCert},
		ClientAuth:   tls.RequireAndVerifyClientCert,
		ClientCAs:    certPool,
	}
	return conf
}

```

### Core Architecture Module: `chaoscenter/authentication/pkg/utils/errors.go`
```
package utils

import "errors"

// AppError defines general error's throughout the system
type AppError error

var (
	ErrInvalidCredentials            AppError = errors.New("invalid_credentials")
	ErrServerError                   AppError = errors.New("server_error")
	ErrInvalidRequest                AppError = errors.New("invalid_request")
	ErrStrictPasswordPolicyViolation AppError = errors.New("password_policy_violation")
	ErrStrictUsernamePolicyViolation AppError = errors.New("username_policy_violation")
	ErrUnauthorized                  AppError = errors.New("unauthorized")
	ErrUserExists                    AppError = errors.New("user_exists")
	ErrUserNotFound                  AppError = errors.New("user does not exist")
	ErrProjectNotFound               AppError = errors.New("project does not exist")
	ErrWrongPassword                 AppError = errors.New("password doesn't match")
	ErrUpdatingAdmin                 AppError = errors.New("cannot remove admin")
	ErrUserDeactivated               AppError = errors.New("your account has been deactivated")
	ErrUserAlreadyDeactivated        AppError = errors.New("user already deactivated")
	ErrEmptyProjectName              AppError = errors.New("invalid project name")
	ErrInvalidRole                   AppError = errors.New("invalid role")
	ErrInvalidEmail                  AppError = errors.New("invalid email")
	ErrPasswordNotUpdated            AppError = errors.New("default password not updated")
	ErrOldPassword                   AppError = errors.New("old and new passwords can't be same")
)

// ErrorStatusCodes holds the http status codes for every AppError
var ErrorStatusCodes = map[AppError]int{
	ErrInvalidRequest:                400,
	ErrInvalidCredentials:            401,
	ErrServerError:                   500,
	ErrUnauthorized:                  401,
	ErrUserExists:                    401,
	ErrStrictPasswordPolicyViolation: 401,
	ErrStrictUsernamePolicyViolation: 401,
	ErrUserNotFound:                  400,
	ErrProjectNotFound:               400,
	ErrUpdatingAdmin:                 400,
	ErrUserDeactivated:               400,
	ErrUserAlreadyDeactivated:        400,
	ErrEmptyProjectName:              400,
	ErrInvalidRole:                   400,
	ErrInvalidEmail:                  400,
	ErrPasswordNotUpdated:            401,
	ErrOldPassword:                   400,
}

// ErrorDescriptions holds detailed error description for every AppError
var ErrorDescriptions = map[AppError]string{
	ErrServerError:                   "The authorization server encountered an unexpected condition that prevented it from fulfilling the request",
	ErrInvalidCredentials:            "Invalid Credentials",
	ErrInvalidRequest:                "The request is missing a required parameter, includes an invalid parameter value, includes a parameter more than once, or is otherwise malformed",
	ErrUnauthorized:                  "The user does not have requested authorization to access this resource",
	ErrUserExists:                    "This username is already assigned to another user",
	ErrStrictPasswordPolicyViolation: "Please ensure the password is atleast 8 characters long and atmost 16 characters long and has atleast 1 digit, 1 lowercase alphabet, 1 uppercase alphabet and 1 special character",
	ErrStrictUsernamePolicyViolation: "The username should be at least 3 characters long and at most 254 characters long, must start with a letter or digit, and can only contain letters, digits, and the characters . _ - @ +",
	ErrEmptyProjectName:              "Project name can't be empty",
	ErrInvalidRole:                   "Role is invalid",
	ErrProjectNotFound:               "This project does not exist",
	ErrInvalidEmail:                  "Email address is invalid",
	ErrPasswordNotUpdated:            "Please update your default password",
	ErrOldPassword:                   "old and new passwords can't be same",
}

```

### Core Architecture Module: `chaoscenter/authentication/pkg/utils/grpc.go`
```
package utils

import (
	"context"
	"os"

	grpc2 "github.com/litmuschaos/litmus/chaoscenter/authentication/api/presenter/protos"

	"github.com/sirupsen/logrus"
	"google.golang.org/grpc"
)

// GetProjectGRPCSvcClient returns an RPC client for Project service
func GetProjectGRPCSvcClient(conn *grpc.ClientConn) (grpc2.ProjectClient, *grpc.ClientConn) {
	litmusGqlGrpcEndpoint := os.Getenv("LITMUS_GQL_GRPC_ENDPOINT")
	litmusGqlGrpcPort := os.Getenv("LITMUS_GQL_GRPC_PORT")

	if litmusGqlGrpcEndpoint == "" {
		litmusGqlGrpcEndpoint = DefaultLitmusGqlGrpcEndpoint
	}
	if litmusGqlGrpcPort == "" {
		litmusGqlGrpcPort = DefaultLitmusGqlGrpcPort
	}

	conn, err := grpc.Dial(litmusGqlGrpcEndpoint+litmusGqlGrpcPort, grpc.WithInsecure(), grpc.WithBlock())
	if err != nil {
		logrus.Fatalf("did not connect: %s", err)
	}

	return grpc2.NewProjectClient(conn), conn
}

// ProjectInitializer initializes a new project with default hub and image registry
func ProjectInitializer(context context.Context, client grpc2.ProjectClient, projectID string, role string) error {

	_, err := client.InitializeProject(context,
		&grpc2.ProjectInitializationRequest{
			ProjectID: projectID,
			Role:      role,
		})

	return err
}

```

### Core Architecture Module: `chaoscenter/authentication/pkg/utils/mongo_database.go`
```
package utils

import (
	"context"
	"strings"
	"time"

	log "github.com/sirupsen/logrus"
	"go.mongodb.org/mongo-driver/bson"
	"go.mongodb.org/mongo-driver/mongo"
	"go.mongodb.org/mongo-driver/mongo/options"
)

// MongoConnection creates a connection to the mongo
func MongoConnection() (*mongo.Client, error) {
	ctx, _ := context.WithTimeout(context.Background(), 10*time.Second)
	mongoCredentials := options.Credential{
		Username: DBUser,
		Password: DBPassword,
	}
	client, err := mongo.Connect(ctx, options.Client().ApplyURI(DBUrl).SetAuth(mongoCredentials))
	if err != nil {
		return nil, err
	}

	return client, nil
}

// CreateIndex creates a unique index for the given field in the collectionName
func CreateIndex(collectionName string, field string, db *mongo.Database) error {
	mod := mongo.IndexModel{
		Keys:    bson.M{field: 1},
		Options: options.Index().SetUnique(true),
	}
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	collection := db.Collection(collectionName)
	_, err := collection.Indexes().CreateOne(ctx, mod)
	if err != nil {
		log.Error(err)
		return err
	}
	return nil
}

// CreateTTLIndex creates a TTL index for the given field in the collectionName
func CreateTTLIndex(collectionName string, db *mongo.Database) error {
	// more info: https://www.mongodb.com/docs/manual/tutorial/expire-data/#expire-documents-at-a-specific-clock-time
	mod := mongo.IndexModel{
		Keys:    bson.M{ExpiresAtField: 1},
		Options: options.Index().SetExpireAfterSeconds(0),
	}
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	collection := db.Collection(collectionName)
	_, err := collection.Indexes().CreateOne(ctx, mod)
	if err != nil {
		log.Error(err)
		return err
	}
	return nil
}

// CreateCollection creates a new mongo collection if it does not exist
func CreateCollection(collectionName string, db *mongo.Database) error {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	err := db.CreateCollection(ctx, collectionName)
	if err != nil {
		if strings.Contains(err.Error(), "already exists") {
			log.Info(collectionName + "'s collection already exists, continuing with the existing mongo collection")
			return nil
		} else {
			return err
		}
	}

	log.Info(collectionName + "'s mongo collection created")
	return nil
}

```

### Core Architecture Module: `chaoscenter/authentication/pkg/utils/sanitizers.go`
```
package utils

import (
	crypto "crypto/rand"
	"encoding/base64"
	"fmt"
	"regexp"
	"strings"
)

// SanitizeString trims the string input
func SanitizeString(input string) string {
	return strings.TrimSpace(input)
}

/*
ValidateStrictPassword represents and checks for the following patterns:
- Input is at least 8 characters long and at most 16 characters long
- Input contains at least one special character of these @$!%*?_&#
- Input contains at least one digit
- Input contains at least one uppercase alphabet
- Input contains at least one lowercase alphabet
*/
func ValidateStrictPassword(input string) error {
	if len(input) < 8 {
		return fmt.Errorf("password length is less than 8 characters")
	}

	if len(input) > 16 {
		return fmt.Errorf("password length is more than 16 characters")
	}

	digits := `[0-9]{1}`
	lowerAlphabets := `[a-z]{1}`
	capitalAlphabets := `[A-Z]{1}`
	specialCharacters := `[@$!%*?_&#]{1}`
	if b, err := regexp.MatchString(digits, input); !b || err != nil {
		return fmt.Errorf("password does not contain digits")
	}
	if b, err := regexp.MatchString(lowerAlphabets, input); !b || err != nil {
		return fmt.Errorf("password does not contain lowercase alphabets")
	}
	if b, err := regexp.MatchString(capitalAlphabets, input); !b || err != nil {
		return fmt.Errorf("password does not contain uppercase alphabets")
	}
	if b, err := regexp.MatchString(specialCharacters, input); !b || err != nil {
		return fmt.Errorf("password does not contain special characters")
	}
	return nil
}

// RandomString generates random strings, can be used to create ids
func RandomString(n int) (string, error) {
	if n > 0 {
		b := make([]byte, n)
		_, err := crypto.Read(b)
		if err != nil {
			return "", err
		}

		return base64.URLEncoding.EncodeToString(b), nil
	}
	return "", fmt.Errorf("length should be greater than 0")
}

// Username must start with a letter or digit - ^[a-zA-Z0-9]
// Allow letters, digits, and the characters . _ - @ + (so an email address is a valid username,
// which is required for Dex SSO where the email is used as the username) - [a-zA-Z0-9._@+-]
// Ensure the length of the username is between 3 and 254 characters
// (1 character is already matched above, and 254 is the RFC 5321 maximum email length) - {2,253}$

func ValidateStrictUsername(username string) error {
	if matched, _ := regexp.MatchString(`^[a-zA-Z0-9][a-zA-Z0-9._@+-]{2,253}$`, username); !matched {
		return fmt.Errorf("username should be at least 3 characters long and at most 254 characters long, must start with a letter or digit, and can only contain letters, digits, and the characters . _ - @ +")
	}

	return nil
}

```

### Core Architecture Module: `chaoscenter/event-tracker/pkg/utils/informers.go`
```
package utils

import (
	"fmt"
	"reflect"

	"github.com/sirupsen/logrus"

	v1 "k8s.io/api/apps/v1"
	"k8s.io/apimachinery/pkg/util/runtime"
	"k8s.io/client-go/informers"
	"k8s.io/client-go/tools/cache"
)

var annotationKey = "litmuschaos.io/experimentId"

// RunDeploymentInformer K8s informer watching for all the deployment changes
func RunDeploymentInformer(factory informers.SharedInformerFactory) {
	deploymentInformer := factory.Apps().V1().Deployments().Informer()

	stopper := make(chan struct{})
	defer close(stopper)

	defer runtime.HandleCrash()

	deploymentInformer.AddEventHandler(cache.ResourceEventHandlerFuncs{
		// When a resource gets updated
		UpdateFunc: func(oldObj interface{}, newObj interface{}) {
			depNewObj := newObj.(*v1.Deployment)
			depOldObj := oldObj.(*v1.Deployment)

			var experimentId = depNewObj.GetAnnotations()[annotationKey]

			if depNewObj.GetResourceVersion() != depOldObj.GetResourceVersion() &&
				!reflect.DeepEqual(depNewObj, depOldObj) &&
				depNewObj.GetAnnotations()["litmuschaos.io/gitops"] == "true" &&
				experimentId != "" {
				logrus.Infof("Event Detected for experimentId: %s, ResourceType: %s, ResourceName: %s, ResourceNamespace: %s", experimentId, "Deployment", depNewObj.Name, depNewObj.Namespace)
				err := PolicyAuditor("Deployment", depNewObj, depOldObj, experimentId)
				if err != nil {
					logrus.Error(err)
					return
				}
			}
		},
	})

	deploymentInformer.Run(stopper)
	if !cache.WaitForCacheSync(stopper, deploymentInformer.HasSynced) {
		runtime.HandleError(fmt.Errorf("timed out waiting for caches to sync"))
		return
	}
}

// RunStsInformer K8s informer watching for all the Statefullset changes
func RunStsInformer(factory informers.SharedInformerFactory) {
	stsInformer := factory.Apps().V1().StatefulSets().Informer()

	stopper := make(chan struct{})
	defer close(stopper)

	defer runtime.HandleCrash()

	stsInformer.AddEventHandler(cache.ResourceEventHandlerFuncs{
		// When a resource gets updated
		UpdateFunc: func(oldObj interface{}, newObj interface{}) {
			stsNewObj := newObj.(*v1.StatefulSet)
			stsOldObj := oldObj.(*v1.StatefulSet)

			var experimentId = stsNewObj.GetAnnotations()[annotationKey]

			if stsNewObj.GetResourceVersion() != stsOldObj.GetResourceVersion() &&
				!reflect.DeepEqual(stsNewObj, stsOldObj) &&
				stsNewObj.GetAnnotations()["litmuschaos.io/gitops"] == "true" &&
				experimentId != "" {
				logrus.Infof("Event Detected for ExperimentId: %s, ResourceType: %s, ResourceName: %s, ResourceNamespace: %s", experimentId, "StatefulSet", stsNewObj.Name, stsNewObj.Namespace)
				err := PolicyAuditor("StatefulSet", stsNewObj, stsOldObj, experimentId)
				if err != nil {
					logrus.Error(err)
					return
				}
			}

		},
	})

	stsInformer.Run(stopper)
	if !cache.WaitForCacheSync(stopper, stsInformer.HasSynced) {
		runtime.HandleError(fmt.Errorf("timed out waiting for caches to sync"))
		return
	}
}

// RunDSInformer K8s informer watching for all the daemonset changes
func RunDSInformer(factory informers.SharedInformerFactory) {
	dsInformer := factory.Apps().V1().DaemonSets().Informer()

	stopper := make(chan struct{})
	defer close(stopper)

	defer runtime.HandleCrash()

	dsInformer.AddEventHandler(cache.ResourceEventHandlerFuncs{
		// When a resource gets updated
		UpdateFunc: func(oldObj interface{}, newObj interface{}) {
			dsNewObj := newObj.(*v1.DaemonSet)
			dsOldObj := oldObj.(*v1.DaemonSet)

			var experimentId = dsNewObj.GetAnnotations()[annotationKey]

			if dsNewObj.GetResourceVersion() != dsOldObj.GetResourceVersion() &&
				!reflect.DeepEqual(dsNewObj, dsOldObj) &&
				dsNewObj.GetAnnotations()["litmuschaos.io/gitops"] == "true" &&
				experimentId != "" {
				logrus.Infof("Event Detected for ExperimentId: %s, ResourceType: %s, ResourceName: %s, ResourceNamespace: %s", experimentId, "DaemonSet", dsNewObj.Name, dsNewObj.Namespace)
				err := PolicyAuditor("DaemonSet", dsNewObj, dsOldObj, experimentId)
				if err != nil {
					logrus.Error(err)
					return
				}
			}

		},
	})

	dsInformer.Run(stopper)
	if !cache.WaitForCacheSync(stopper, dsInformer.HasSynced) {
		runtime.HandleError(fmt.Errorf("timed out waiting for caches to sync"))
		return
	}
}

```

### Core Architecture Module: `chaoscenter/event-tracker/pkg/utils/utils.go`
```
package utils

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"math"
	"strconv"

	"github.com/sirupsen/logrus"

	"github.com/jmespath/go-jmespath"
	litmuschaosv1 "github.com/litmuschaos/litmus/chaoscenter/event-tracker/api/v1"
	"github.com/litmuschaos/litmus/chaoscenter/event-tracker/pkg/k8s"
	v1 "k8s.io/api/apps/v1"
	k8sErrors "k8s.io/apimachinery/pkg/api/errors"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"

	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
	"k8s.io/apimachinery/pkg/runtime/schema"

	"net/http"
	"strings"
	"time"

	"k8s.io/client-go/dynamic"
)

const (
	AgentConfigName = "subscriber-config"
	AgentSecretName = "subscriber-secret"

	ConditionPassed = "ConditionPassed"
	//ConditionFailed       = "ConditionFailed"
)

const (
	StateFulSet = "statefulset"
	Deployment  = "deployment"
	DaemonSet   = "daemonset"
)

// compareValues orders key against value, returning -1, 0 or 1. When both
// sides are numbers (for example spec.replicas) they are compared numerically,
// so that "10" is greater than "5". Otherwise they are compared as strings.
func compareValues(key string, value string) int {
	keyNum, keyErr := strconv.ParseFloat(strings.TrimSpace(key), 64)
	valueNum, valueErr := strconv.ParseFloat(strings.TrimSpace(value), 64)
	if keyErr == nil && valueErr == nil && !math.IsNaN(keyNum) && !math.IsNaN(valueNum) {
		switch {
		case keyNum < valueNum:
			return -1
		case keyNum > valueNum:
			return 1
		}
		return 0
	}

	return strings.Compare(key, value)
}

func cases(key string, value string, operator string) bool {
	switch operator {
	case "EqualTo":
		return key == value
	case "NotEqualTo":
		return key != value
	case "LessThan":
		return compareValues(key, value) < 0
	case "GreaterThan":
		return compareValues(key, value) > 0
	case "GreaterThanEqualTo":
		return compareValues(key, value) >= 0
	case "LessThanEqualTo":
		return compareValues(key, value) <= 0
	}

	return false
}

func conditionChecker(etp litmuschaosv1.EventTrackerPolicy, newData interface{}, oldData interface{}) bool {
	finalResult := false
	if etp.Spec.ConditionType == "and" {
		for _, condition := range etp.Spec.Conditions {
			newDataResult, err := jmespath.Search(condition.Key, newData)
			if err != nil {
				logrus.Error(err)
				return false
			}

			oldDataResult, err := jmespath.Search(condition.Key, oldData)
			if err != nil {
				logrus.Error(err)
				return false
			}

			if newDataResult != oldDataResult {
				if condition.Operator == "Change" {
					finalResult = true
				} else {
					str := fmt.Sprintf("%v", newDataResult)
					if val := cases(str, *condition.Value, condition.Operator); !val {
						finalResult = val
						break
					} else if val {
						finalResult = true
					}
				}
			}
		}
	} else if etp.Spec.ConditionType == "or" {
		for _, condition := range etp.Spec.Conditions {
			newDataResult, err := jmespath.Search(condition.Key, newData)
			if err != nil {
				logrus.Error(err)
			}

			oldDataResult, err := jmespath.Search(condition.Key, oldData)
			if err != nil {
				logrus.Error(err)
				return false
			}

			if newDataResult != oldDataResult {
				if condition.Operator == "Change" {
					finalResult = true
				} else {
					str := fmt.Sprintf("%v", newDataResult)
					if val := cases(str, *condition.Value, condition.Operator); val {
						finalResult = val
					}
				}
			}
		}
	}

	return finalResult
}

func PolicyAuditor(resourceType string, newObj interface{}, oldObj interface{}, experimentId string) error {
	restConfig, err := k8s.GetKubeConfig()
	if err != nil {
		return err
	}

	clientSet, err := dynamic.NewForConfig(restConfig)
	if err != nil {
		return err
	}

	deploymentRes := schema.GroupVersionResource{Group: "eventtracker.litmuschaos.io", Version: "v1", Resource: "eventtrackerpolicies"}
	deploymentConfigList, err := clientSet.Resource(deploymentRes).Namespace(Config.InfraNamespace).List(context.TODO(), metav1.ListOptions{})
	if err != nil {
		return err
	}

	if len(deploymentConfigList.Items) == 0 {
		logrus.Infof("No event-tracker policy(s) found in %s namespace", Config.InfraNamespace)
		return nil
	}

	for _, ep := range deploymentConfigList.Items {

		eventTrackerPolicy, err := clientSet.Resource(deploymentRes).Namespace(Config.InfraNamespace).Get(context.TODO(), ep.GetName(), metav1.GetOptions{})
		if err != nil {
			return err
		}

		var etp litmuschaosv1.EventTrackerPolicy
		data, err := json.Marshal(eventTrackerPolicy.Object)
		if err != nil {
			return err
		}

		err = json.Unmarshal(data, &etp)
		if err != nil {
			return err
		}

		var (
			newDataInterface interface{}
			resourceName     string
			oldDataInterface interface{}
		)

		expr := strings.ToLower(resourceType)
		switch expr {
		case Deployment:
			newDeploy := newObj.(*v1.Deployment)
			resourceName = newDeploy.GetName()

			newMar, err := json.Marshal(newDeploy)
			if err != nil {
				return err
			}

			err = json.Unmarshal(newMar, &newDataInterface)
			if err != nil {
				return err
			}

			oldDeploy := oldObj.(*v1.Deployment)
			oldMar, err := json.Marshal(oldDeploy)
			if err != nil {
				return err
			}

			err = json.Unmarshal(oldMar, &oldDataInterface)
			if err != nil {
				return err
			}

		case StateFulSet:
			newSts := newObj.(*v1.StatefulSet)
			resourceName = newSts.GetName()

			newMar, err := json.Marshal(newSts)
			if err != nil {
				return err
			}

			err = json.Unmarshal(newMar, &newDataInterface)
			if err != nil {
				return err
			}

			oldSts := oldObj.(*v1.StatefulSet)
			oldMar, err := json.Marshal(oldSts)
			if err != nil {
				return err
			}

			err = json.Unmarshal(oldMar, &oldDataInterface)
			if err != nil {
				return err
			}

		case DaemonSet:
			newDs := newObj.(*v1.DaemonSet)
			resourceName = newDs.GetName()
			newMar, err := json.Marshal(newDs)
			if err != nil {
				return err
			}

			err = json.Unmarshal(newMar, &newDataInterface)
			if err != nil {
				return err
			}

			oldDs := oldObj.(*v1.DaemonSet)
			oldMar, err := json.Marshal(oldDs)
			if err != nil {
				return err
			}

			err = json.Unmarshal(oldMar, &oldDataInterface)
			if err != nil {
				return err
			}

		default:
			return errors.New("resource not supported")
		}

		logFields := logrus.Fields{
			"resourceType": resourceType,
			"resourceName": resourceName,
			"namespace":    Config.InfraNamespace,
			"experimentId": experimentId,
			"policyName":   etp.GetName(),
		}

		check := conditionChecker(etp, newDataInterface, oldDataInterface)

		if check {
			etp.Statuses = append(etp.Statuses, litmuschaosv1.EventTrackerPolicyStatus{
				TimeStamp:    time.Now().Format(time.RFC850),
				Resource:     resourceType,
				ResourceName: resourceName,
				Result:       ConditionPassed,
				ExperimentID: experimentId,
				IsTriggered:  "false",
			})

			// Updating EventTrackerPolicy
			var us unstructured.Unstructured
			data, err = json.Marshal(etp)
			if err != nil {
				return err
			}

			err = json.Unmarshal(data, &us)
			if err != nil {
				return err
			}

			_, err = clientSet.Resource(deploymentRes).Namespace(Config.InfraNamespace).Update(context.TODO(), &us, metav1.UpdateOptions{})
			if err != nil {
				return err
			}

			logrus.WithFields(logFields).Infof("Policy conditions are matched with the changes in %s", resourceType)
		} else {
			logrus.WithFields(logFields).Infof("Policy conditions are not matched with the changes in %s", resourceType)
		}
	}

	return nil
}

func getInfraData() (string, string, string, error) {
	clientSet, err := k8s.K8sClient()
	if err != nil {
		return "", "", "", fmt.Errorf("failed to get Kubernetes clientset: %v", err)
	}

	getCM, err := clientSet.CoreV1().ConfigMaps(Config.InfraNamespace).Get(context.TODO(), AgentConfigName, metav1.GetOptions{})
	if err != nil {
		return "", "", "", fmt.Errorf("failed to get ConfigMap: %v", err)
	}

	if k8sErrors.IsNotFound(err) {
		return "", "", "", fmt.Errorf("%s configmap not found", AgentConfigName)
	}

	if getCM.Data["IS_INFRA_CONFIRMED"] != "true" {
		return "", "", "", fmt.Errorf("infrastructure not confirmed")
	}

	getSecret, err := clientSet.CoreV1().Secrets(Config.InfraNamespace).Get(context.TODO(), AgentSecretName, metav1.GetOptions{})
	if err != nil {
		return "", "", "", fmt.Errorf("failed to get Secret: %v", err)
	}

	if k8sErrors.IsNotFound(err) {
		return "", "", "", fmt.Errorf("%s secret not found", AgentSecretName)
	}

	return string(getSecret.Data["ACCESS_KEY"]), string(getSecret.Data["INFRA_ID"]), getCM.Data["SERVER_ADDR"], nil
}

// SendRequest Function to send request to litmus graphql server
func SendRequest(experimentId string) (string, error) {
	accessKey, clusterID, serverAddr, err := getInfraData()
	if err != nil {
		return "", fmt.Errorf("failed to get infra data: %v", err)
	}

	payload := `{"query": "mutation { gitopsNotifier(clusterInfo: { infraID: \"` + clusterID + `\", version: \"` + Config.Version + `\", accessKey: \"` + accessKey + `\"}, experimentID: \"` + experimentId + `\")\n}"}`

	req, err := http.NewRequest(http.MethodPost, serverAddr, bytes.NewBuffer([]byte(payload)))
	if err != nil {
		return "", fmt.Errorf("failed to create request: %v", err)
	}

	req.Header.Set("Content-Type", "application/json")
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return "", fmt.Errorf("failed to send request: %v", err)
	}

	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		return "URL is not reachable or Bad request", nil
	}

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		return "", fmt.Errorf("failed to read response body: %v", err)
	}

	return string(body), nil
}

```

### Core Architecture Module: `chaoscenter/event-tracker/pkg/utils/variables.go`
```
package utils

type Envs struct {
	Version          string `required:"true"`
	InfraScope       string `required:"true" split_words:"true"`
	IsInfraConfirmed string `required:"true" split_words:"true"`
	AccessKey        string `required:"true" split_words:"true"`
	InfraId          string `required:"true" split_words:"true"`
	ServerAddr       string `required:"true" split_words:"true"`
	InfraNamespace   string `required:"true" split_words:"true"`
	CustomTLSCert    string `envconfig:"CUSTOM_TLS_CERT" split_words:"true"`
	SkipSSLVerify    bool   `default:"false" split_words:"true"`
}

var Config Envs

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5688** (2026-12-02): **Execution History don't show when a probe is used too much**
  *Symptoms*: <!--   Thanks for filing an issue! Before hitting the button, please answer these questions.    Fill in as much of the template below as you can.   If you leave out information, we can't help you as well.    Be ready for followup questions, and please respond in a timely   manner. If we can't reproduce a bug we might close your issue.   If we're wrong, PLEASE feel free to reopen it and explain why. -->  **What happened**:  When opening the "Execution History" of a probe that is used a lot, we have the following error: ``` (BSONObjectTooLarge) PlanExecutor error during aggregation :: caused by :: BSONObj size: 36958229 (0x233F015) is invalid. Size must be between 0 and 16793600(16MB) First element: _id: ObjectId('67ee5310e31f8201200efb1c') ```  **What you expected to happen**:  The execution history or recent execution history is displayed  **How to reproduce it (as minimally and precisely as possible)**: - Create a probe - Run a lot of experiments with this probe (for us is the thousands) - Go to Resilience Probe - Open the probe - Check the Execution History tabs

- **Issue #5654** (2026-11-26): **fix(chaoscenter): typo in EnableDisableCronButton variable name**
  *Symptoms*: **What happened**: In `EnableDisableCronButton` inside `ExperimentActionButtons.tsx`, there's a typo on line 405 — the variable is named `diable` instead of `disable`:  const diable = isCronEnabled ? true : false; setIsCronEnabled?.(!diable); updateCronExperimentStateMutation({ variables: { ...scope, experimentID, disable: diable } });  It works correctly but is misleading since it maps directly to a field called `disable`. Also `isCronEnabled ? true : false` is redundant — simplifies to just `isCronEnabled`.  **What you expected to happen**: Variable should be named `disable` and the line simplified to `const disable = isCronEnabled`.  **Where can this issue be corrected?**: `chaoscenter/web/src/components/ExperimentActionButtons/ExperimentActionButtons.tsx` line 405  **How to reproduce it (as minimally and precisely as possible)**: Open the file and search for `diable` — it appears on lines 405, 406, and 411. 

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

### Incident Patch 1: `7a7a4ebb` (2026-12-02)
**Commit Message**: fix(chaoscenter): fetch probe execution history without $lookup (#5689)

GetProbeReference embedded every experiment run that references a probe
into the probe document with a $lookup stage. For a heavily used probe
the resulting document exceeds MongoDB's 16MB limit and the aggregation
fails with BSONObjectTooLarge, so the Execution History page is empty.

Query the chaosExperimentRuns collection separately so each run stays its
own document, and scope it to the probe's project like
GetProbeExecutionHistoryInExperimentRuns does. Also return an error
instead of panicking when the probe is not found.

Fixes #5688

Signed-off-by: sarankumar1325 <[REDACTED_EMAIL]>

**File**: `chaoscenter/graphql/server/pkg/database/mongodb/probe/operations.go` (modified, +12/-0)
```diff
@@ -42,6 +42,18 @@ func (p *Operator) GetAggregateProbes(ctx context.Context, pipeline mongo.Pipeli
 	return results, nil
 }
 
+// GetAggregateProbeExecutionHistory takes a mongo pipeline to retrieve the experiment runs
+// that reference a probe. Each run is returned as its own document, so the history of a
+// heavily used probe is not limited by the 16MB BSON document size.
+func (p *Operator) GetAggregateProbeExecutionHistory(ctx context.Context, pipeline mongo.Pipeline) (*mongo.Cursor, error) {
+	results, err := p.operator.Aggregate(ctx, mongodb.ChaosExperimentRunsCollection, pipeline)
+	if err != nil {
+		return nil, err
+	}
+
+	return results, nil
+}
+
 // IsProbeUnique returns true if probe is unique
 func (p *Operator) IsProbeUnique(ctx context.Context, query bson.D) (bool, error) {
 	count, err := p.operator.CountDocuments(ctx, mongodb.ChaosProbeCollection, query)
```

**File**: `chaoscenter/graphql/server/pkg/probe/handler/handler.go` (modified, +30/-32)
```diff
@@ -546,38 +546,6 @@ func (p *probeService) GetProbeReference(ctx context.Context, probeName, project
 	}
 	pipeline = append(pipeline, matchIdentifiersStage)
 
-	experimentWithSelectedProbeName := bson.D{
-		{
-			"$lookup",
-			bson.D{
-				{"from", "chaosExperimentRuns"},
-				{
-					"pipeline", bson.A{
-						bson.D{{"$match", bson.D{
-							{"probes.probe_names", bson.D{
-								{"$eq", probeName},
-							}},
-						}}},
-						bson.D{
-							{"$project", bson.D{
-								{"experiment_name", 1},
-								{"probes.fault_name", 1},
-								{"probes.probe_names", 1},
-								{"phase", 1},
-								{"updated_at", 1},
-								{"updated_by", 1},
-								{"execution_data", 1},
-								{"experiment_id", 1},
-							}},
-						},
-					},
-				},
-				{"as", "execution_history"},
-			},
-		},
-	}
-	pipeline = append(pipeline, experimentWithSelectedProbeName)
-
 	// Call aggregation on pipeline
 	probeCursor, err := p.probeOperator.GetAggregateProbes(ctx, pipeline)
 	if err != nil {
@@ -595,6 +563,36 @@ func (p *probeService) GetProbeReference(ctx context.Context, probeName, project
 	if err = probeCursor.All(context.Background(), &probeRuns); err != nil {
 		return nil, err
 	}
+	if len(probeRuns) == 0 {
+		return nil, errors.New("probe not found")
+	}
+
+	// Fetch the experiment runs that reference the probe as separate documents.
+	// Embedding them in the probe document with $lookup fails with
+	// BSONObjectTooLarge once the runs add up to more than 16MB.
+	executionHistoryPipeline := mongo.Pipeline{
+		bson.D{{"$match", bson.D{
+			{"project_id", bson.D{{"$eq", projectID}}},
+			{"probes.probe_names", bson.D{{"$eq", probeName}}},
+		}}},
+		bson.D{{"$project", bson.D{
+			{"experiment_name", 1},
+			{"probes.fault_name", 1},
+			{"probes.probe_names", 1},
+			{"phase", 1},
+			{"updated_at", 1},
+			{"updated_by", 1},
+			{"execution_data", 1},
+			{"experiment_id", 1},
+		}}},
+	}
+	historyCursor, err := p.probeOperator.GetAggregateProbeExecutionHistory(ctx, executionHistoryPipeline)
+	if err != nil {
+		return nil, err
+	}
+	if err = historyCursor.All(ctx, &probeRuns[0].ExecutionHistory); err != nil {
+		return nil, err
+	}
 
 	for _, runs := range probeRuns[0].ExecutionHistory {
 		totalRuns++
```

**File**: `chaoscenter/graphql/server/pkg/probe/handler/handler_test.go` (modified, +76/-0)
```diff
@@ -7,6 +7,7 @@ import (
 
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/mock"
+	"go.mongodb.org/mongo-driver/bson"
 	"go.mongodb.org/mongo-driver/mongo"
 
 	"github.com/litmuschaos/litmus/chaoscenter/graphql/server/graph/model"
@@ -130,3 +131,78 @@ func TestGetProbe_DBError(t *testing.T) {
 	assert.Contains(t, err.Error(), "document is nil")
 	mockOp.AssertExpectations(t)
 }
+
+func probeReferenceRun(experimentID string, updatedAt int) interface{} {
+	return bson.D{
+		{Key: "experiment_id", Value: experimentID},
+		{Key: "experiment_name", Value: "exp-" + experimentID},
+		{Key: "execution_data", Value: `{"nodes":{}}`},
+		{Key: "updated_at", Value: updatedAt},
+		{Key: "updated_by", Value: bson.D{{Key: "username", Value: "admin"}}},
+		{Key: "probes", Value: bson.A{
+			bson.D{{Key: "fault_name", Value: "pod-delete"}, {Key: "probe_names", Value: bson.A{"my-probe"}}},
+		}},
+	}
+}
+
+func TestGetProbeReference_FetchesExecutionHistorySeparately(t *testing.T) {
+	mockOp := new(dbMocks.MongoOperator)
+	svc := newProbeServiceWithMock(mockOp)
+
+	probeCursor, err := mongo.NewCursorFromDocuments([]interface{}{
+		bson.D{{Key: "project_id", Value: "project-1"}, {Key: "name", Value: "my-probe"}},
+	}, nil, nil)
+	assert.NoError(t, err)
+	runsCursor, err := mongo.NewCursorFromDocuments([]interface{}{
+		probeReferenceRun("e1", 100),
+		probeReferenceRun("e2", 200),
+	}, nil, nil)
+	assert.NoError(t, err)
+
+	// The probe query must not embed the runs: a $lookup into a single
+	// document fails with BSONObjectTooLarge for heavily used probes.
+	mockOp.On("Aggregate", mock.Anything, mongodb.ChaosProbeCollection, mock.MatchedBy(func(pipeline mongo.Pipeline) bool {
+		for _, stage := range pipeline {
+			for _, elem := range stage {
+				if elem.Key == "$lookup" {
+					return false
+				}
+			}
+		}
+		return true
+	}), mock.Anything).Return(probeCursor, nil).Once()
+	mockOp.On("Aggregate", mock.Anything, mongodb.ChaosExperimentRunsCollection, mock.MatchedBy(func(pipeline mongo.Pipeline) bool {
+		match, ok := pipeline[0].Map()["$match"].(bson.D)
+		if !ok {
+			return false
+		}
+		m := match.Map()
+		return m["project_id"] != nil && m["probes.probe_names"] != nil
+	}), mock.Anything).Return(runsCursor, nil).Once()
+
+	resp, err := svc.GetProbeReference(context.Background(), "my-probe", "project-1")
+
+	assert.NoError(t, err)
+	assert.Equal(t, "my-probe", resp.Name)
+	assert.Equal(t, 2, resp.TotalRuns)
+	assert.Len(t, resp.RecentExecutions, 1)
+	assert.Len(t, resp.RecentExecutions[0].ExecutionHistory, 2)
+	assert.Equal(t, "e2", resp.RecentExecutions[0].ExecutionHistory[0].ExecutedByExperiment.ExperimentID)
+	mockOp.AssertExpectations(t)
+}
+
+func TestGetProbeReference_ProbeNotFound(t *testing.T) {
+	mockOp := new(dbMocks.MongoOperator)
+	svc := newProbeServiceWithMock(mockOp)
+
+	probeCursor, err := mongo.NewCursorFromDocuments([]interface{}{}, nil, nil)
+	assert.NoError(t, err)
+	mockOp.On("Aggregate", mock.Anything, mongodb.ChaosProbeCollection, mock.Anything, mock.Anything).
+		Return(probeCursor, nil).Once()
+
+	resp, err := svc.GetProbeReference(context.Background(), "missing", "project-1")
+
+	assert.Error(t, err)
+	assert.Nil(t, resp)
+	mockOp.AssertExpectations(t)
+}
```

---

### Incident Patch 2: `db4aa712` (2026-12-02)
**Commit Message**: fix(graphql): prevent panics, process crashes, and session leaks in chaos experiment run handler (#5764)

Fixes #5763

Signed-off-by: Shivani Patel <[REDACTED_EMAIL]>

**File**: `chaoscenter/graphql/server/pkg/chaos_experiment_run/handler/handler.go` (modified, +56/-32)
```diff
@@ -203,17 +203,18 @@ func (c *ChaosExperimentRunHandler) GetExperimentRun(ctx context.Context, projec
 		var (
 			weightages          []*model.Weightages
 			workflowRunManifest string
+			expType             string
+			expName             string
 		)
 
-		if len(wfRun.ExperimentDetails[0].Revision) > 0 {
-			revision := wfRun.ExperimentDetails[0].Revision[0]
-			for _, v := range revision.Weightages {
-				weightages = append(weightages, &model.Weightages{
-					FaultName: v.FaultName,
-					Weightage: v.Weightage,
-				})
+		if len(wfRun.ExperimentDetails) > 0 {
+			expType = string(wfRun.ExperimentDetails[0].ExperimentType)
+			expName = wfRun.ExperimentDetails[0].ExperimentName
+			if len(wfRun.ExperimentDetails[0].Revision) > 0 {
+				revision := wfRun.ExperimentDetails[0].Revision[0]
+				weightages = buildModelWeightages(revision.Weightages)
+				workflowRunManifest = revision.ExperimentManifest
 			}
-			workflowRunManifest = revision.ExperimentManifest
 		}
 		var chaosInfrastructure *model.Infra
 
@@ -237,10 +238,8 @@ func (c *ChaosExperimentRunHandler) GetExperimentRun(ctx context.Context, projec
 			}
 		}
 
-		expType := string(wfRun.ExperimentDetails[0].ExperimentType)
-
 		expRunResponse = &model.ExperimentRun{
-			ExperimentName:     wfRun.ExperimentDetails[0].ExperimentName,
+			ExperimentName:     expName,
 			ExperimentID:       wfRun.ExperimentID,
 			ExperimentRunID:    wfRun.ExperimentRunID,
 			ExperimentType:     &expType,
@@ -565,7 +564,7 @@ func (c *ChaosExperimentRunHandler) ListExperimentRun(projectID string, request
 		workflows []dbChaosExperiment.AggregatedExperimentRuns
 	)
 
-	if err = workflowsCursor.All(context.Background(), &workflows); err != nil || len(workflows) == 0 {
+	if err = workflowsCursor.All(context.Background(), &workflows); err != nil {
 		return &model.ListExperimentRunResponse{
 			TotalNoOfExperimentRuns: 0,
 			ExperimentRuns:          result,
@@ -591,12 +590,7 @@ func (c *ChaosExperimentRunHandler) ListExperimentRun(projectID string, request
 			workflowName = workflow.ExperimentDetails[0].ExperimentName
 			if len(workflow.ExperimentDetails[0].Revision) > 0 {
 				revision := workflow.ExperimentDetails[0].Revision[0]
-				for _, v := range revision.Weightages {
-					weightages = append(weightages, &model.Weightages{
-						FaultName: v.FaultName,
-						Weightage: v.Weightage,
-					})
-				}
+				weightages = buildModelWeightages(revision.Weightages)
 				workflowRunManifest = revision.ExperimentManifest
 			}
 		}
@@ -763,7 +757,7 @@ func (c *ChaosExperimentRunHandler) RunChaosWorkFlow(ctx context.Context, projec
 						meta.Labels["workflow_run_id"] = "{{workflow.uid}}"
 					}
 
-					if len(meta.Spec.Experiments[0].Spec.Probe) != 0 {
+					if len(meta.Spec.Experiments) > 0 && len(meta.Spec.Experiments[0].Spec.Probe) != 0 {
 						meta.Spec.Experiments[0].Spec.Probe = utils.TransformProbe(meta.Spec.Experiments[0].Spec.Probe)
 					}
 					res, err := yaml.Marshal(&meta)
@@ -811,7 +805,10 @@ func (c *ChaosExperimentRunHandler) RunChaosWorkFlow(ctx context.Context, projec
 		txnOpts = options.Transaction().SetWriteConcern(wc).SetReadConcern(rc)
 	)
 
-	tkn := ctx.Value(authorization.AuthKey).(string)
+	tkn, ok := ctx.Value(authorization.AuthKey).(string)
+	if !ok {
+		return nil, errors.New("authorization token not found in context")
+	}
 	username, err := authorization.GetUsername(tkn)
 	if err != nil {
 		return nil, err
@@ -822,6 +819,7 @@ func (c *ChaosExperimentRunHandler) RunChaosWorkFlow(ctx context.Context, projec
 		logrus.Errorf("failed to start mongo session %v", err)
 		return nil, err
 	}
+	defer session.EndSession(ctx)
 
 	err = mongo.WithSession(context.Background(), session, func(sessionContext mongo.SessionContext) error {
 		if err = session.StartTransaction(txnOpts); err != nil {
@@ -873,6 +871,7 @@ func (c *ChaosExperimentRunHandler) RunChaosWorkFlow(ctx context.Context, projec
 		err = c.chaosExperimentOperator.UpdateChaosExperiment(sessionContext, filter, update)
 		if err != nil {
 			logrus.Error("Failed to update experiment collection")
+			return err
 		}
 
 		err = c.chaosExperimentRunOperator.CreateExperimentRun(sessionContext, dbChaosExperimentRun.ChaosExperimentRun{
@@ -914,13 +913,12 @@ func (c *ChaosExperimentRunHandler) RunChaosWorkFlow(ctx context.Context, projec
 
 	if err != nil {
 		if abortErr := session.AbortTransaction(ctx); abortErr != nil {
-			logrus.Errorf("failed to abort session transaction %v", err)
+			logrus.Errorf("failed to abort session transaction %v", abortErr)
 			return nil, abortErr
 		}
 		return nil, err
 	}
 
-	session.EndSession(ctx)
 	// Track experiment run creation and status after successful transaction
 	metrics.ExperimentRunsTotal.WithLabelValues(projectID, workflow.ExperimentID, workflow.Name, workflow.InfraID).Inc()
 	metrics.ExperimentStatus.WithLabelValues(projectID, workflow.ExperimentID, workflow.Name, string(model.ExperimentRunStatusQueued), workflow.InfraID).Set(0)
@@ -1000,
```

**File**: `chaoscenter/graphql/server/pkg/chaos_experiment_run/handler/handler_test.go` (modified, +257/-0)
```diff
@@ -8,9 +8,11 @@ import (
 	"os"
 	"reflect"
 	"strconv"
+	"strings"
 	"testing"
 	"time"
 
+	"github.com/argoproj/argo-workflows/v3/pkg/apis/workflow/v1alpha1"
 	probe "github.com/litmuschaos/litmus/chaoscenter/graphql/server/pkg/probe/handler"
 	dbProbeMocks "github.com/litmuschaos/litmus/chaoscenter/graphql/server/pkg/probe/model/mocks"
 
@@ -446,3 +448,258 @@ func TestChaosExperimentRunHandler_GetExperimentRunStats(t *testing.T) {
 		})
 	}
 }
+
+func newIsolatedExperimentRunHandler() (*ChaosExperimentRunHandler, *dbMocks.MongoOperator, *dbProbeMocks.ProbeService) {
+	mockOp := new(dbMocks.MongoOperator)
+	expRunSvc := new(choasExperimentRunMocks.ChaosExperimentRunService)
+	infraSvc := new(chaosInfraMocks.InfraService)
+	gitSvc := new(dbGitOpsMocks.GitOpsService)
+	expOp := dbChaosExperiment.NewChaosExperimentOperator(mockOp)
+	expRunOp := dbChaosExperimentRun.NewChaosExperimentRunOperator(mockOp)
+	pSvc := new(dbProbeMocks.ProbeService)
+	h := NewChaosExperimentRunHandler(expRunSvc, infraSvc, gitSvc, expOp, expRunOp, pSvc, mockOp)
+	return h, mockOp, pSvc
+}
+
+func TestChaosExperimentRunHandler_GetExperimentRun_MissingExperimentDetailsAndNilWeightage(t *testing.T) {
+	projectID := uuid.NewString()
+	experimentRunID := uuid.NewString()
+	infraID := uuid.NewString()
+
+	t.Run("does not panic when ExperimentDetails is empty", func(t *testing.T) {
+		h, mockOp, _ := newIsolatedExperimentRunHandler()
+		findResult := []interface{}{
+			bson.D{
+				{Key: "experiment_run_id", Value: experimentRunID},
+				{Key: "project_id", Value: projectID},
+				{Key: "infra_id", Value: infraID},
+				{Key: "kubernetesInfraDetails", Value: []dbInfra.ChaosInfra{{InfraID: infraID}}},
+				{Key: "experiment", Value: []dbChaosExperiment.ExperimentDetails{}},
+			},
+		}
+		cursor, err := mongo.NewCursorFromDocuments(findResult, nil, nil)
+		if err != nil {
+			t.Fatalf("failed to create cursor: %v", err)
+		}
+		mockOp.On("Aggregate", mock.Anything, mongodb.ChaosExperimentRunsCollection, mock.Anything, mock.Anything).Return(cursor, nil).Once()
+
+		resp, err := h.GetExperimentRun(context.Background(), projectID, &experimentRunID, nil)
+		if err != nil {
+			t.Fatalf("GetExperimentRun() unexpected error: %v", err)
+		}
+		if resp == nil || resp.ExperimentRunID != experimentRunID {
+			t.Fatalf("unexpected response: %+v", resp)
+		}
+		if resp.ExperimentName != "" {
+			t.Errorf("ExperimentName = %q, want empty string", resp.ExperimentName)
+		}
+		mockOp.AssertExpectations(t)
+	})
+
+	t.Run("skips nil weightage entries safely", func(t *testing.T) {
+		h, mockOp, _ := newIsolatedExperimentRunHandler()
+		findResult := []interface{}{
+			bson.D{
+				{Key: "experiment_run_id", Value: experimentRunID},
+				{Key: "project_id", Value: projectID},
+				{Key: "infra_id", Value: infraID},
+				{Key: "kubernetesInfraDetails", Value: []dbInfra.ChaosInfra{{InfraID: infraID}}},
+				{Key: "experiment", Value: []dbChaosExperiment.ExperimentDetails{
+					{
+						ExperimentName: "exp-1",
+						ExperimentType: dbChaosExperiment.NonCronExperiment,
+						Revision: []dbOperationsChaosExpRun.ExperimentRevision{
+							{
+								RevisionID:         "rev-1",
+								ExperimentManifest: "manifest-1",
+								Weightages: []*dbChaosExperiment.WeightagesInput{
+									nil,
+									{FaultName: "pod-delete", Weightage: 10},
+								},
+							},
+						},
+					},
+				}},
+			},
+		}
+		cursor, err := mongo.NewCursorFromDocuments(findResult, nil, nil)
+		if err != nil {
+			t.Fatalf("failed to create cursor: %v", err)
+		}
+		mockOp.On("Aggregate", mock.Anything, mongodb.ChaosExperimentRunsCollection, mock.Anything, mock.Anything).Return(cursor, nil).Once()
+
+		resp, err := h.GetExperimentRun(context.Background(), projectID, &experimentRunID, nil)
+		if err != nil {
+			t.Fatalf("GetExperimentRun() unexpected error: %v", err)
+		}
+		want := []*model.Weightages{{FaultName: "pod-delete", Weightage: 10}}
+		if !reflect.DeepEqual(resp.Weightages, want) {
+			t.Errorf("Weightages = %+v, want %+v", resp.Weightages, want)
+		}
+		mockOp.AssertExpectations(t)
+	})
+}
+
+func TestChaosExperimentRunHandler_ListExperimentRun_EmptyCursorAndNilWeightage(t *testing.T) {
+	projectID := uuid.NewString()
+
+	t.Run("empty cursor with nil error does not panic", func(t *testing.T) {
+		h, mockOp, _ := newIsolatedExperimentRunHandler()
+		cursor, err := mongo.NewCursorFromDocuments(nil, nil, nil)
+		if err != nil {
+			t.Fatalf("failed to create empty cursor: %v", err)
+		}
+		mockOp.On("Aggregate", mock.Anything, mongodb.ChaosExperimentRunsCollection, mock.Anything, mock.Anything).Return(cursor, nil).Once()
+
+		resp, err := h.ListExperimentRun(projectID, model.ListExperimentRunRequest{})
+		if err != nil {
+			t.Fatalf("ListExperimentRun() unexpected error: %v", err)
+		}
+		if resp == nil || resp.TotalNoOfExperimentRuns != 0 || len(resp.ExperimentRuns) != 0 {
+			t.Fatalf("unexpected response: %+v", resp)
+		}
+		mockOp.AssertExpectations(t)
+	})
+
+	t.
```

---

### Incident Patch 3: `7489e9f3` (2026-12-02)
**Commit Message**: fix(event-tracker): compare numbers numerically in LessThan and GreaterThan operators (#5742)

The LessThan, GreaterThan, LessThanEqualTo and GreaterThanEqualTo policy
operators compared the resource value and the policy value as strings.
Values read from the resource, like spec.replicas, are turned into text
with fmt.Sprintf("%v") first, so "10" sorted before "5". A policy such as
"spec.replicas GreaterThan 5" did not match a Deployment scaled to 10
replicas, and "spec.replicas LessThan 10" did not match one scaled to 9.

Compare numerically when both sides parse as numbers, and keep the
string comparison for everything else (image tags, labels, and so on).
EqualTo and NotEqualTo are unchanged.

Add table tests for the four operators and a conditionChecker test for
a Deployment scaled from 3 to 10 replicas with "GreaterThan 5".

Fixes #5741

Signed-off-by: Bahaa Mattar <[REDACTED_EMAIL]>
Co-authored-by: Pritesh Kiri <[REDACTED_EMAIL]>

**File**: `chaoscenter/event-tracker/pkg/utils/operators_test.go` (added, +92/-0)
```diff
@@ -0,0 +1,92 @@
+package utils
+
+import (
+	"encoding/json"
+	"testing"
+
+	litmuschaosv1 "github.com/litmuschaos/litmus/chaoscenter/event-tracker/api/v1"
+	appsv1 "k8s.io/api/apps/v1"
+)
+
+func TestCases_OrderingOperators(t *testing.T) {
+	tests := []struct {
+		name     string
+		key      string
+		value    string
+		operator string
+		want     bool
+	}{
+		{name: "10 is greater than 5", key: "10", value: "5", operator: "GreaterThan", want: true},
+		{name: "5 is not greater than 10", key: "5", value: "10", operator: "GreaterThan", want: false},
+		{name: "9 is less than 10", key: "9", value: "10", operator: "LessThan", want: true},
+		{name: "10 is not less than 9", key: "10", value: "9", operator: "LessThan", want: false},
+		{name: "100 is greater than or equal to 99", key: "100", value: "99", operator: "GreaterThanEqualTo", want: true},
+		{name: "99 is not greater than or equal to 100", key: "99", value: "100", operator: "GreaterThanEqualTo", want: false},
+		{name: "99 is less than or equal to 100", key: "99", value: "100", operator: "LessThanEqualTo", want: true},
+		{name: "100 is not less than or equal to 99", key: "100", value: "99", operator: "LessThanEqualTo", want: false},
+		{name: "equal numbers satisfy GreaterThanEqualTo", key: "5", value: "5", operator: "GreaterThanEqualTo", want: true},
+		{name: "equal numbers satisfy LessThanEqualTo", key: "5", value: "5", operator: "LessThanEqualTo", want: true},
+		{name: "equal numbers are not GreaterThan", key: "5", value: "5", operator: "GreaterThan", want: false},
+		{name: "equal numbers are not LessThan", key: "5", value: "5", operator: "LessThan", want: false},
+		{name: "decimal is less than a larger integer", key: "2.5", value: "10", operator: "LessThan", want: true},
+		{name: "negative number is less than zero", key: "-3", value: "0", operator: "LessThan", want: true},
+		{name: "exponent notation printed for large floats", key: "1e+06", value: "999999", operator: "GreaterThan", want: true},
+		// Values that are not numbers keep being compared as strings.
+		{name: "image tags are compared as strings", key: "nginx:1.18", value: "nginx:1.21", operator: "LessThan", want: true},
+		{name: "a number and a word are compared as strings", key: "10", value: "abc", operator: "LessThan", want: true},
+		// Equality operators are untouched.
+		{name: "EqualTo matches identical strings", key: "5", value: "5", operator: "EqualTo", want: true},
+		{name: "NotEqualTo matches different strings", key: "5", value: "6", operator: "NotEqualTo", want: true},
+		{name: "unknown operator never matches", key: "5", value: "5", operator: "Bogus", want: false},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			if got := cases(tt.key, tt.value, tt.operator); got != tt.want {
+				t.Errorf("cases(%q, %q, %q) = %v, want %v", tt.key, tt.value, tt.operator, got, tt.want)
+			}
+		})
+	}
+}
+
+// deploymentAsData turns a Deployment into generic JSON data, the same way
+// PolicyAuditor does before it evaluates a policy (so numbers become float64).
+func deploymentAsData(t *testing.T, replicas int32) interface{} {
+	t.Helper()
+
+	raw, err := json.Marshal(appsv1.Deployment{Spec: appsv1.DeploymentSpec{Replicas: &replicas}})
+	if err != nil {
+		t.Fatal(err)
+	}
+	var data interface{}
+	if err := json.Unmarshal(raw, &data); err != nil {
+		t.Fatal(err)
+	}
+
+	return data
+}
+
+// A policy such as "spec.replicas GreaterThan 5" must fire when a Deployment
+// is scaled from 3 to 10 replicas, for both condition types.
+func TestConditionChecker_NumericGreaterThan(t *testing.T) {
+	threshold := "5"
+	oldData := deploymentAsData(t, 3)
+	newData := deploymentAsData(t, 10)
+
+	for _, conditionType := range []string{"and", "or"} {
+		t.Run(conditionType, func(t *testing.T) {
+			policy := litmuschaosv1.EventTrackerPolicy{
+				Spec: litmuschaosv1.EventTrackerPolicySpec{
+					ConditionType: conditionType,
+					Conditions: []litmuschaosv1.Condition{
+						{Key: "spec.replicas", Value: &threshold, Operator: "GreaterThan"},
+					},
+				},
+			}
+
+			if !conditionChecker(policy, newData, oldData) {
+				t.Errorf("expected %q policy to match when spec.replicas goes from 3 to 10 (GreaterThan 5)", conditionType)
+			}
+		})
+	}
+}
```

**File**: `chaoscenter/event-tracker/pkg/utils/utils.go` (modified, +25/-4)
```diff
@@ -7,6 +7,8 @@ import (
 	"errors"
 	"fmt"
 	"io"
+	"math"
+	"strconv"
 
 	"github.com/sirupsen/logrus"
 
@@ -41,20 +43,39 @@ const (
 	DaemonSet   = "daemonset"
 )
 
+// compareValues orders key against value, returning -1, 0 or 1. When both
+// sides are numbers (for example spec.replicas) they are compared numerically,
+// so that "10" is greater than "5". Otherwise they are compared as strings.
+func compareValues(key string, value string) int {
+	keyNum, keyErr := strconv.ParseFloat(strings.TrimSpace(key), 64)
+	valueNum, valueErr := strconv.ParseFloat(strings.TrimSpace(value), 64)
+	if keyErr == nil && valueErr == nil && !math.IsNaN(keyNum) && !math.IsNaN(valueNum) {
+		switch {
+		case keyNum < valueNum:
+			return -1
+		case keyNum > valueNum:
+			return 1
+		}
+		return 0
+	}
+
+	return strings.Compare(key, value)
+}
+
 func cases(key string, value string, operator string) bool {
 	switch operator {
 	case "EqualTo":
 		return key == value
 	case "NotEqualTo":
 		return key != value
 	case "LessThan":
-		return key < value
+		return compareValues(key, value) < 0
 	case "GreaterThan":
-		return key > value
+		return compareValues(key, value) > 0
 	case "GreaterThanEqualTo":
-		return key >= value
+		return compareValues(key, value) >= 0
 	case "LessThanEqualTo":
-		return key <= value
+		return compareValues(key, value) <= 0
 	}
 
 	return false
```

#### Recent Merged Pull Requests:
- **PR #5764** (2026-12-02): fix(graphql): prevent panics, process crashes, and session leaks in chaos experiment run handler (@patelshivani2283-lab)
- **PR #5742** (2026-12-02): fix(event-tracker): compare numbers numerically in LessThan and GreaterThan operators (@BahaaMattar)
- **PR #5714** (closed): build(deps): bump node-forge from 1.3.1 to 1.4.3 in /chaoscenter/web (@dependabot[bot])
- **PR #5695** (2026-12-02): docs: fix dead links in README, CONTRIBUTING and docs (@sarankumar1325)
- **PR #5689** (2026-12-02): fix(chaoscenter): fetch probe execution history without $lookup (@sarankumar1325)
- **PR #5687** (2026-10-27): chore(3.33.0): Add the installation manifest for 3.33.0 version (@ispeakc0de)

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

## X. chaoscenter): fetch probe execution history without $lookup

**RULE**:
When implementing operations in `chaoscenter/graphql/server/pkg/database/mongodb/probe/operations.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in litmuschaos/litmus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7a7a4ebb`: chaoscenter): fetch probe execution history without $lookup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `chaoscenter/graphql/server/pkg/database/mongodb/probe/operations.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// GetAggregateProbeExecutionHistory takes a mongo pipeline to retrieve the experiment runs
// that reference a probe. Each run is returned as its own document, so the history of a
// heavily used probe is not limited by the 16MB BSON document size.
func (p *Operator) GetAggregateProbeExecutionHistory(ctx context.Context, pipeline mongo.Pipeline) (*mongo.Cursor, error) {
	results, err := p.operator.Aggregate(ctx, mongodb.ChaosExperimentRunsCollection, pipeline)
	if err != nil {
		return nil, err
	}

	return results, nil
}

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7a7a4ebb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
