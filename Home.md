# Tables

`      

	categories
		id: autoInc
		name: string
		start_msg: string long
		finish_msg: string long
		tile_image: string

	questions
		id: autoInc
		category_id: id from categories table
		text: string
		maxSelect: integer
		minSelect: integer
		options: json/textLong

	completed_category
		id: autoInc
		category_id: id from categories table
		user_id: id from users table


        users
		id: autoInc
		age: 
		country:
		state:
		city:
		sampraday:
		qualification:
		gmail: string/unique	

# APIs
        /login_gmail
	REQUEST
		method: POST
		params: {
			gmail_id: 'ejaz.portal@gmail.com'
		}
	RESPONSE
		{
			success: true,
			data: 
				return token with

				CASE 1
				if provided gmail_id is exist in users table return that record

				CASE 2
				if provided gmail_id is not exist in users table than insert
				new row in users table with all blank column except gmail_id
				and return {}
			
		}

------------------------------------------------------------------------------------------

	/settings
	REQUEST 
		method: POST
		params: {}
	RESPONSE
		{
			success: true,
			data: {
				promo:{
					videoUrl: '',
					text: ''
				}
			}
		}

------------------------------------------------------------------------------------------

	/categories
	REQUEST 
		method: POST
		params: {}
	RESPONSE
		{
			success: true,
			data: [
				{
					id,
					name,
					start_msg,
					finish_msg,
					tile_image,
					copmleted
				},
				{
					id,
					name,
					start_msg,
					finish_msg,
					tile_image,
					copmleted
				},
				.
				.
				.
			]

			NOTE
			make a join query between users, categories, completed_category table
			to obtain above data fromat
		}