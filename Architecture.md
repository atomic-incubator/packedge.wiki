# Project architecture

-   [Project architecture](#project-architecture)
    -   [App](#app)
        -   [Pages](#pages)
        -   [API routes](#api-routes)
    -   [Hooks](#hooks)
    -   [Context](#context)
        -   [Simple context](#simple-context)
        -   [Complex context](#complex-context)
            -   [Actions](#actions)
            -   [Reducer](#reducer)
            -   [Provider](#provider)
    -   [Components](#components)
    -   [Schemas](#schemas)
    -   [Types](#types)
    -   [Lib](#lib)
    -   [Utils](#utils)
    -   [Services](#services)
    -   [Vendors](#vendors)
    -   [Database](#database)
        -   [Models](#models)
        -   [Repositories](#repositories)
        -   [DTOs](#dtos)
    -   [Middlewares](#middlewares)

## App

The `app/` directory contains the applications pages and api routes and lies at the project root directory.

### Pages

### API routes

## Hooks

The `hooks/` directory is set at the root folder and contains custom hooks.

It can be separated into subfolders which are named according to the domain they are in charge of.

For example, a `hooks/` directory could contain the following subfolders:

-   `users/`: Custom hooks in charge of specific logic about users.
-   `customers/`: Custom hooks in charge of specific logic about customers.
-   `payments/`: Custom hooks in chage of specifi logic about payment methods.
-   `utils/`: Utility custom hooks like `useDevice`, `useUpdateEffect`, `useTimeOut`, etc.

## Context

The `context/` directory is set at the root folder and contains [React Contexts](https://react.dev/reference/react/createContext) that can be used to hold and provider shared states accross the components tree.

### Simple context

Simple contexts are the ones which do not contain a complex logic and are simply used to share a simple state.

They are set in a folder named from the context name. Take a simple `AuthContext` for sharing auth state as an example:

-   `context/`
    -   `auth/`
        -   `provider.tsx`: The component which provides context state and value.
        -   `index.ts`: The context declaration.
        -   `useAuth`: The hook that allows a component to use the context.

Here is an example of what the `index.ts` file contains:

```typescript
'use client';

import { type Session } from 'next-auth';
import { createContext } from 'react';

import { IUser } from '@/types/user.type';
import { LoadingState } from '@/types/utils/loading.type';
import { Permission } from '@/utils/roles';

export type AuthContextValue = {
	currentUser: IUser | null;
	fetchCurrentUser: () => Promise<IUser>,
	updateCurrentUser: (user: IUser) => Promise<void>,
	updateSession: () => Promise<Session | null>;
	can: (action: Permission) => boolean;
	loading: LoadingState,
	error: string | null,
	status: 'authenticated' | 'loading' | 'unauthenticated',
};

const AuthContext = createContext<AuthContextValue | null>(null);
export default AuthContext;
```

Here is an example of what the `provider.tsx` file contains:

```typescript
'use client';

import { usePathname, useRouter } from 'next/navigation';
import { signOut, useSession } from 'next-auth/react';
import { FC, ReactNode, useCallback, useEffect, useMemo, useState } from 'react';

import { getCurrentLoggedInUser } from '@/services/auth.service';
import { IUser } from '@/types/user.type';
import { LoadingState } from '@/types/utils/loading.type';
import { ApiError } from '@/utils/error';
import { USER_NOT_FOUND_ERROR } from '@/utils/error/error-codes';
import { Permission } from '@/utils/roles';

import AuthContext from '.';

const UNAUTH_WHITELIST_PATHNAMES = [
	'/signin',
	'/signup',
	'/forgot-password',
];

type AuthProviderProps = {
	children: ReactNode;
};

const AuthProvider: FC<AuthProviderProps> = ({ children }) => {

	const [ currentUser, setCurrentUser ] = useState<IUser | null>(null);
	const [ loading, setLoading ] = useState<LoadingState>('idle');
	const [ error, setError ] = useState<string | null>(null);

	const router = useRouter();
	const pathname = usePathname();
	const [ , basePathname ] = pathname.split('/');
	const { status, update } = useSession();

	useEffect(() => {
		if (status === 'loading') {
			setLoading('pending');
		}
		if (status === 'authenticated') {
			getCurrentLoggedInUser()
				.then(user => {
					if (user.is_disabled) {
						signOut()
							.catch(error => {
								console.error(error);
								setLoading('error');
								setError(error.message);
							});
					}
					setCurrentUser(user);
					setLoading('idle');
				})
				.catch(error => {
					const apiError = error as ApiError<unknown>;
					if (apiError.code === USER_NOT_FOUND_ERROR) {
						signOut()
							.catch(error => {
								console.error(error);
								setLoading('error');
								setError(error.message);
							});
					} else {
						console.error(apiError);
						setLoading('error');
						setError(apiError.message);
					}
				});
		}
		if (status === 'unauthenticated') {
			if (!UNAUTH_WHITELIST_PATHNAMES.includes(`/${ basePathname }`)) {
				router.replace('/signin');
			}
			setCurrentUser(null);
			setLoading('idle');
		}
	// eslint-disable-next-line react-hooks/exhaustive-deps
	}, [ status ]);

	const fetchCurrentUser = useCallback(async () => {
		try {
			const user = await getCurrentLoggedInUser();
			setCurrentUser(user);
			return user;
		} catch (error) {
			throw error;
		}
	}, [ setCurrentUser ]);

	const updateCurrentUser = useCallback(async (user: IUser) => {
		setCurrentUser({
			...currentUser,
			...user,
		});
		try {
			await update();
			return;
		} catch (error) {
			throw error;
		}
	}, [ setCurrentUser, currentUser, update ]);

	const updateSession = useCallback(async () => {
		return await update();
	}, [ update ]);

	const can = useCallback((action: Permission) => currentUser ? action[ currentUser.role ] : false, [ currentUser ]);

	const contextValues = useMemo(() => ({
		currentUser,
		fetchCurrentUser,
		updateCurrentUser,
		loading,
		error,
		updateSession,
		status,
		can,
	}), [
		currentUser,
		fetchCurrentUser,
		updateCurrentUser,
		loading,
		error,
		updateSession,
		status,
		can,
	]);

	return(
		<AuthContext.Provider value={ contextValues }>
			{ children }
		</AuthContext.Provider>
	);

};

export default AuthProvider;
```

Here is an example of what the `useAuth.ts` file contains:

```typescript
import { useContext } from 'react';

import AuthContext from '.';

const useAuth = () => {
	const context = useContext(AuthContext);
	if (!context) {
		throw new Error('useAuth was used outside of its Provider.');
	}
	return context;
};

export default useAuth;
```

### Complex context

Complex contexts are the ones which do contain a complex logic and are used to share complex states and functions. They usally use a `useReducer` hook for managing the complex state instead of using a simple `useState`.

They are set in a folder named from the context name. Take a complex `UsersContext` for sharing a complex state as an example:

-   `context/`
    -   `users/`
        -   `provider.tsx`: The component which provides context state and value.
        -   `reducer.ts`: The file containing the logic of the reducer.
        -   `actions.ts`: The file containing the list of possible actions of the reducer.
        -   `index.ts`: The context declaration.
        -   `useUsers`: The hook that allows a component to use the context.

#### Actions

Here is an example of `actions.ts`:

```typescript
import { IUpdateUser } from '@/types/user.type';

import { UsersState } from './users.reducer';

export const USERS_SET_STATE_ACTION = 'users/setState';
export const USERS_UPDATE_ACTION = 'users/update';
export const USERS_PENDING_ACTION = 'users/pending';
export const USERS_ERROR_ACTION = 'users/error';
export const USERS_IDLE_ACTION = 'users/idle';

export type SetUsersStatePayload = Partial<Omit<UsersState, 'loading' | 'error'>>; 
type SetUsersStateAction = {
	type: typeof USERS_SET_STATE_ACTION;
	payload: SetUsersStatePayload;
}

export type UpdateUsersPayload = IUpdateUser[];
type UpdateUsersAction = {
	type: typeof USERS_UPDATE_ACTION;
	payload: UpdateUsersPayload;
}

type PendingUsersAction = {
	type: typeof USERS_PENDING_ACTION;
}

export type ErrorUsersPayload = string;
type ErrorUsersAction = {
	type: typeof USERS_ERROR_ACTION;
	payload: ErrorUsersPayload;
}

type IdleUsersAction = {
	type: typeof USERS_IDLE_ACTION;
}

export type UsersReducerAction = SetUsersStateAction | UpdateUsersAction | PendingUsersAction | ErrorUsersAction | IdleUsersAction;
```

#### Reducer

Here is an example of `reducer.ts`:

```typescript
import { Reducer } from 'react';

import { IUser } from '@/types/user.type';
import { LoadingState } from '@/types/utils/loading.type';

import { USERS_ERROR_ACTION, USERS_IDLE_ACTION, USERS_PENDING_ACTION, USERS_SET_STATE_ACTION, USERS_UPDATE_ACTION, UsersReducerAction } from './users.actions';

export type UsersState = {
	users: IUser[];
	total: number;
	loading: LoadingState;
	error?: string;
}

const usersReducer: Reducer<UsersState, UsersReducerAction> = (state, action) => {
	switch (action.type) {
		case USERS_SET_STATE_ACTION:
			return {
				...state,
				...action.payload, 
			};
		case USERS_IDLE_ACTION:
			return {
				...state,
				loading: 'idle',
			};
		case USERS_PENDING_ACTION:
			return {
				...state,
				loading: 'pending',
			};
		case USERS_ERROR_ACTION:
			return {
				...state,
				loading: 'error',
				error: action.payload,
			};
		case USERS_UPDATE_ACTION:
			return {
				...state,
				users: state.users.map(user => {
					const userToUpdate = action.payload.find(({ id }) => id === user.id);
					if (userToUpdate) {
						return {
							...user,
							...userToUpdate,
						};
					}
					return user;
				}),
			};
		default:
			return state;
	}
};

export default usersReducer;
```

#### Provider

Here is an example of a `provider.tsx`:

```typescript
'use client';

import { ReactNode, useCallback, useEffect, useMemo, useReducer } from 'react';

import useFetchUsers from '@/hooks/users/useFetchUsers';
import { IUpdateUser, IUser } from '@/types/user.type';
import { LoadingState, LoadingStateError } from '@/types/utils/loading.type';

import { SetUsersStatePayload, USERS_ERROR_ACTION, USERS_IDLE_ACTION, USERS_PENDING_ACTION, USERS_SET_STATE_ACTION, USERS_UPDATE_ACTION } from './users.actions';
import usersReducer, { UsersState } from './users.reducer';

import UsersContext from '.';

const INITIAL_STATE: UsersState = {
	users: [],
	total: 0,
	loading: 'idle',
};


type UsersProviderProps = {
	children: ReactNode;
	users?: IUser[],
	total?: number,
}

const UsersProvider = ({ users: initialUsersState = [], total = 0, children }: UsersProviderProps) => {

	const [ state, dispatch ] = useReducer(usersReducer, {
		...INITIAL_STATE,
		total,
		users: initialUsersState, 
	});

	const { refetch, routeParams, data, isLoading, error } = useFetchUsers();

	const updateUsers = useCallback((...usersToUpdate: IUpdateUser[]) => {
		dispatch({
			type: USERS_UPDATE_ACTION,
			payload: usersToUpdate,
		});
	}, []);

	const setUsersState = useCallback((newState: SetUsersStatePayload) => {
		dispatch({
			type: USERS_SET_STATE_ACTION,
			payload: newState,
		});
	}, []);

	const setLoadingState = useCallback(<T extends LoadingState>(loading: T, ...error: LoadingStateError<T>) => {
		switch (loading) {
			case 'pending':
				dispatch({ type: USERS_PENDING_ACTION });
				break;
			case 'error':
				dispatch({
					type: USERS_ERROR_ACTION,
					payload: error[ 0 ] as string,
				});
				break;
			default:
				dispatch({ type: USERS_IDLE_ACTION });
				break;
		}
	}, []);

	useEffect(() => {
		if (isLoading) {
			setLoadingState('pending');
		}
		if (error) {
			console.error(error);
			setLoadingState('error', error.message);
		}
		if (data) {
			setUsersState({
				users: data.users,
				total: data.total,
			});
			setLoadingState('idle');
		}
	// eslint-disable-next-line react-hooks/exhaustive-deps
	}, [ isLoading, error, data ]);

	const contextValues = useMemo(() => ({
		...state,
		setUsersState,
		updateUsers,
		setLoadingState,
		refetchUsers: refetch,
		routeParams,
	}), [
		state,
		setUsersState,
		updateUsers,
		setLoadingState,
		refetch,
		routeParams,
	]);

	return(
		<UsersContext.Provider value={ contextValues }>
			{ children }
		</UsersContext.Provider>
	);

};

export default UsersProvider;
```

## Components

The `components/` directory is set at the root folder and contains reusable UI components.

The components are separated into multiple subfolder which correspond to component categories:

-   `ui/`: For generic UI components like buttons, cards, or dialogs.
-   `layout/`: For layout components like headers or footers.
-   `form/`: For form components like inputs, selects or datepickers.
-   `nav/`: For navigation components like sidebars, navbars, or menus.
-   `icons/`: For SVG icon components.
-   `utils/`: For utility components.

## Schemas

The `schemas/` directory is set at the root folder and contains files that are used for data validation.

For example, when an API request is send from the client to the backend, the client don't know about the data it will retreive in response.

To ensure the quality of the code and the reliability of the data, we use a schema to check if the data is corresponding to what we expect.

Here is a schema named `UserSchema` using Zod library:

```ts
export const UserSchema = z.object({
	id: z.coerce.string().min(1, 'Cannot be empty.'),
	email: z.coerce.string().email().min(1, 'Cannot be empty.'),
	has_email_verified: z.coerce.boolean(),
	first_name: z.coerce.string().nullable(),
	last_name: z.coerce.string().nullable(),
	role: z.enum(UserRolesWithOwner),
	birth_date: z.coerce.date().nullable().optional(),
	gender: z.enum(HumanGendersArray).optional(),
	username: z.coerce.string(),
	phone_number: z.coerce.string(),
	photo_url: z.coerce.string().nullable(),
	photo_key: z.coerce.string().nullable(),
	is_disabled: z.coerce.boolean(),
	provider_data: z.enum(AuthProviders),
	created_at: z.coerce.date().nullable(),
	updated_at: z.coerce.date().nullable(),
	created_by: z.coerce.string().min(1, 'Cannot be empty.').nullable(),
	updated_by: z.coerce.string().min(1, 'Cannot be empty.').nullable(),
	last_login_date: z.coerce.date().nullable(),
	has_password: z.coerce.boolean(),
});
```

Then, in the `users.service.ts` file, on each API call which we expect the response body should contain an object corresponding to this schema, we should parse the response body with this schema:

```ts
export const updateUser = async (userToUpdate: UpdateUserDTO, csrfToken: string, options?: FetcherOptions): Promise<IUser> => {
	try {
		const formData = objectToFormData({
			...userToUpdate,
			id: typeof userToUpdate.id === 'string' ? userToUpdate.id : userToUpdate.id.toHexString(),
		});
		const data = await fetcher('/api/users', {
			method: 'PUT',
			body: formData,
			...options,
			csrfToken,
		});
		return UserSchema.parse(data);
	} catch (error) {
		throw error;
	}
};
```

We can also infer a TypeScript type from a schema:

```ts
type User = z.infer<typeof UserSchema>;
```

This way, we are not forced to create a full TypeScript type. We can just use the schema to create a type from it.

## Types

The `types/` directory is set at the root folder and contains types files. They are used to declare TypeScript types and interfaces that can be used accross the app.

Here is an example with a `user.type.ts` file:

```ts
export interface IUser {
	id: string;
	email: string;
	has_email_verified: boolean;
	first_name: string | null;
	last_name: string | null;
	username: string;
	phone_number: string;
	photo_url: string;
	is_disabled: boolean;
	last_login_date: Date | null;
	created_at: Date | null;
	updated_at: Date | null;
	created_by: string | null;
	updated_by: string | null;
}

export interface IUserWithPassword extends IUser {
	password: string;
}
```

## Lib

The `lib/` directory is set at the root folder and contains files that are used as an abstraction layer between libraries and app code.

Here is an example with the `jsonwebtoken` library. We created a file named `jwt.ts`:

```ts
import jwt from 'jsonwebtoken';

import { TokenAction } from '@/types/token.type';
import { IUser } from '@/types/user.type';

export const generateToken = (user: IUser, expirationDate: Date | number, action: TokenAction) => {
	const { JWT_SECRET } = process.env;
	if (!JWT_SECRET) {
		throw new Error('No secret provided for JWT.');
	}
	const token = jwt.sign({
		email: user.email,
		exp: expirationDate ? expirationDate : Math.floor(Date.now() / 1000) + (60 * 60),
		action,
	}, JWT_SECRET);
	return token;
};

export const verifyToken = (token: string) => {
	const { JWT_SECRET } = process.env;
	if (!JWT_SECRET) {
		throw new Error('No secret provided for JWT.');
	}
	return jwt.verify(token, JWT_SECRET);
};
```

## Utils

The `utils/` directory is set at the root folder and contains files which are dedicated to factorize the app. Each file in this folder contains utility functions that can be globaly used in the app.

Here is an example with a `date.util.ts` file:

```ts
export const isSameDay = (dateToCheck: Date, date: Date) => {
	return dateToCheck.getDate() === date.getDate()
		&& dateToCheck.getMonth() === date.getMonth()
		&& dateToCheck.getFullYear() === date.getFullYear();
};

export const getAgeFromDate = (date: Date) => {
	const today = new Date();
	const birthDate = new Date(date);
	let age = today.getFullYear() - birthDate.getFullYear();
	const m = today.getMonth() - birthDate.getMonth();
	if (m < 0 || (m === 0 && today.getDate() < birthDate.getDate())) {
		age--;
	}
	return age;
};
```

> Each directory or subdirectory of the app can contain a `utils` folder.
>
> It allows us to factorize some logic and place it in utility functions that can be reused inside the same directory/subdirectory files.

## Services

The `services/` directory is set at the root folder and contains files which are dedicated to communicate with internal API.

For example, in case of a blog application, we could have a file named `posts.service.ts` which contains functions that call the internal blog posts API routes:

```ts
const fetchPosts = async () => {
	try {
		const response = await fetch(`/api/posts`);
		const data = await response.json();
		if (!response.ok) {
			throw data;
		}
		return data;
	} catch (error) {
		throw error;
	}
};

const createPost = async (postToCreate: z.infer<typeof CreatePostSchema>) => {
	try {
		const response = await fetch(`/api/posts`, {
			method: 'POST',
			body: JSON.stringify(postToCreate),
			headers: { 'Content-Type': 'application/json' },
		});
		const data = await response.json();
		if (!response.ok) {
			throw data;
		}
		return data;
	} catch (error) {
		throw error;
	}
};
```

## Vendors

The `vendors/` directory is set at the root folder and contains files which are dedicated to communicate with external services API.

For example, we could have a file named `nasa.vendor.ts` which contains functions that call the Nasa API:

```ts
const nasaApiURL = 'https://ssd.jpl.nasa.gov/api/horizons.api';

const requestMarsEphemeris = async () => {
	try {
		const response = await fetch(`${ nasaApiURL }?format=text&COMMAND='499'&OBJ_DATA='YES'&MAKE_EPHEM='YES'&EPHEM_TYPE='OBSERVER'&CENTER='500@399'&START_TIME='2006-01-01'&STOP_TIME='2006-01-20'&STEP_SIZE='1%20d'&QUANTITIES='1,9,20,23,24,29`);
		const data = await response.json();
		if (!response.ok) {
			throw data;
		}
		return data;
	} catch (error) {
		throw error;
	}
};
```

## Database

The `database` directory is set at the root folder and contains files and folders which are dedicated to communicate with the database.

Each subfolder of `database` should be corresponding to a database table or collection.

For example, for the `User` table, there should be a `user/` folder in the `database` directory.

The `user/` folder should contain 3 files:

-   `user.model.ts`: a file containing the schema configuration of the table or collection.
-   `user.repository.ts`: a file containing functions that communicates with the database through the model.
-   `user.dto.ts`: a file containing data transfer objects and schema validation for the repository.

Sometimes, if you uses a NoSQL database like MongoDB, a collection can contain complex documents with embedded objects difined with subschemas. When a collection contains subschemas, we should set models, repositories and dtos in subfolders:

-   `models/`:
    -   `user.model.ts`
    -   `role.model.ts`
-   `repositories/`
    -   `user.repository.ts`
    -   `role.repository.ts`
-   `dtos/`
    -   `user.dto.ts`
    -   `role.dto.ts`

### Models

Example from `user.model.ts` using MongoDB and mongoose:

```ts
import { Schema, model, models, Model, Types } from 'mongoose';
import mongooseLeanVirtuals from 'mongoose-lean-virtuals';

import { AuthProviders, IUserWithPassword, UserRolesWithOwner } from '@/types/user.type';
import { HumanGendersArray } from '@/types/utils/human.type';

const userSchema = new Schema<IUserWithPassword>({
	email: {
		type: String,
		required: true,
		trim: true,
		lowercase: true,
		unique: true,
		index: true,
	},
	has_email_verified: {
		type: Boolean,
		default: false,
	},
	password: { type: String },
	role: {
		type: String,
		enum: UserRolesWithOwner,
		default: 'user',
	},
	username: { type: String },
	first_name: {
		type: String,
		default: null, 
	},
	last_name: {
		type: String,
		default: null, 
	},
	birth_date: {
		type: Date,
		default: null,
	},
	gender: {
		type: String,
		enum: HumanGendersArray,
		default: 'unspecified',
	},
	phone_number: { type: String },
	photo_url: {
		type: String,
		default: null, 
	},
	photo_key: {
		type: String,
		default: null, 
	},
	is_disabled: {
		type: Boolean,
		default: false,
	},
	provider_data: {
		type: String,
		enum: AuthProviders,
		default: 'email',
	},
	updated_by: {
		type: Types.ObjectId,
		default: null,
	},
	created_by: {
		type: Types.ObjectId,
		default: null,
	},
	last_login_date: {
		type: Date,
		default: null,
	},
	has_password: { type: Boolean },
}, {
	timestamps: {
		createdAt: 'created_at',
		updatedAt: 'updated_at',
	},
});

userSchema.virtual('id').get(function getVirtualId () {
	return this._id.toHexString();
});

userSchema.set('toObject', { virtuals: true });
userSchema.set('toJSON', {
	virtuals: true,
	flattenObjectIds: true,
	versionKey: false, 
});

userSchema.plugin(mongooseLeanVirtuals);

const UserModel: Model<IUserWithPassword> = models.User || model<IUserWithPassword>('User', userSchema);

export default UserModel;
```

### Repositories

Example of repository from `user.repository.ts`:

```ts
import { CreateUserDTO, SignupUserDTO, UpdateUserDTO } from './user.dto';
import UserModel from './user.model';

export const createUser = async (userToCreate: CreateUserDTO | SignupUserDTO): Promise<ICreatedUser> => {
	try {
		const createdUserDoc = await UserModel.create({ ...userToCreate });
		const createdUser: Optional<IUserWithPassword, 'password'> = createdUserDoc.toObject();
		delete createdUser.password;
		return createdUser as ICreatedUser;
	} catch (error) {
		throw error;
	}
};

export const updateUser = async (userToUpdate: UpdateUserDTO, options?: UpdateQueryOptions): Promise<IUser | null> => {
	try {
		const updatedUserDoc = await UserModel.findByIdAndUpdate(userToUpdate.id, { $set: { ...userToUpdate } }, { new: options?.newDocument || false });
		const updatedUser: Optional<IUserWithPassword, 'password'> | null = updatedUserDoc?.toObject() || null;
		if (updatedUser) {
			delete updatedUser.password;
		}
		return updatedUser;
	} catch (error) {
		throw error;
	}
};
```

### DTOs

Example of DTO from `user.dto.ts`:

```ts
export const SignUpUserSchema = object({
	email: string().email('Please, provide a valid email address.').min(1, 'Required.'),
	password: string().min(8, 'At least 8 characters.'),
});

export type SignupUserDTO = z.infer<typeof SignUpUserSchema>;

export const CreateUserSchema = object({
	username: string().min(1, 'Required.'),
	email: string().email('Please, provide a valid email address.').min(1, 'Required.'),
	phone_number: string(),
	role: z.enum(UserRoles).default('user'),
	is_disabled: z.enum([ 'true', 'false' ]).transform(value => value === 'true').default('false'),
});

export type CreateUserDTO = z.infer<typeof CreateUserSchema> & {
	provider_data: AuthProvider,
	created_by: string | null;
	photo_key: string | null;
	has_password: boolean;
	first_name?: string;
	last_name?: string;
	birth_date?: Date | null;
	gender?: HumanGender;
};

export const UpdateUserSchema = object({
	username: string().optional(),
	email: string().email('Please, provide a valid email address.').optional(),
	phone_number: string().optional(),
	role: z.enum(UserRoles).optional(),
	is_disabled: z.enum([ 'true', 'false' ]).transform(value => value === 'true').optional(),
	id: string().min(1, 'Required.'),
});

export type UpdateUserDTO = Omit<z.infer<typeof UpdateUserSchema>, 'id' | 'role'> & {
	id: string;
	role?: UserRoleWithOwner,
	updated_by: string | null;
	has_email_verified?: boolean;
	photo_key?: string | null;
	last_login_date?: Date | null;
	gender?: HumanGender;
	first_name?: string | null;
	last_name?: string | null;
	birth_date?: Date | null;
};
```

## Middlewares
