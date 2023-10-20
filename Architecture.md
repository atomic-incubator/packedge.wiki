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

## Context

### Simple context

### Complex context

#### Actions

#### Reducer

#### Provider

## Components

## Schemas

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

### Models

### Repositories

### DTOs

## Middlewares
