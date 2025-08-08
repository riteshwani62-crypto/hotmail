import { useState } from 'react'
import { Button } from "/components/ui/button"
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from "/components/ui/card"
import { Input } from "/components/ui/input"
import { Label } from "/components/ui/label"
import { Textarea } from "@/components/ui/textarea"
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select"
import { Mail, Users, Settings, Send, CheckCircle, XCircle, AlertCircle, Plus, Trash2, Home } from "lucide-react"

interface HotmailAccount {
  id: string
  email: string
  displayName: string
  isActive: boolean
}

interface Email {
  id: string
  from: string
  to: string[]
  subject: string
  body: string
  sentAt: Date
  markedAsNotSpam: boolean
}

export default function HotmailMailSender() {
  const [accounts, setAccounts] = useState<HotmailAccount[]>([
    { id: '1', email: 'user1@hotmail.com', displayName: 'User 1', isActive: true },
    { id: '2', email: 'user2@hotmail.com', displayName: 'User 2', isActive: true }
  ])
  
  const [sentEmails, setSentEmails] = useState<Email[]>([])
  const [activeTab, setActiveTab] = useState<'dashboard' | 'compose' | 'accounts'>('dashboard')
  
  // Form states
  const [newAccountEmail, setNewAccountEmail] = useState('')
  const [newAccountPassword, setNewAccountPassword] = useState('')
  const [selectedAccount, setSelectedAccount] = useState('')
  const [recipients, setRecipients] = useState('')
  const [subject, setSubject] = useState('')
  const [body, setBody] = useState('')
  const [isSending, setIsSending] = useState(false)
  const [sendStatus, setSendStatus] = useState<'idle' | 'success' | 'error'>('idle')
  const [statusMessage, setStatusMessage] = useState('')

  const addAccount = () => {
    if (newAccountEmail && newAccountPassword) {
      const newAccount: HotmailAccount = {
        id: Date.now().toString(),
        email: newAccountEmail,
        displayName: newAccountEmail.split('@')[0],
        isActive: true
      }
      setAccounts([...accounts, newAccount])
      setNewAccountEmail('')
      setNewAccountPassword('')
      setStatusMessage('Account added successfully!')
      setTimeout(() => setStatusMessage(''), 3000)
    }
  }

  const removeAccount = (id: string) => {
    setAccounts(accounts.filter(account => account.id !== id))
  }

  const sendEmail = async () => {
    if (!selectedAccount || !recipients || !subject || !body) {
      setSendStatus('error')
      setStatusMessage('Please fill all fields')
      return
    }

    setIsSending(true)
    setSendStatus('idle')
    
    // Simulate API call delay
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    const email: Email = {
      id: Date.now().toString(),
      from: selectedAccount,
      to: recipients.split(',').map(r => r.trim()),
      subject,
      body,
      sentAt: new Date(),
      markedAsNotSpam: true
    }
    
    setSentEmails([email, ...sentEmails])
    setRecipients('')
    setSubject('')
    setBody('')
    setIsSending(false)
    setSendStatus('success')
    setStatusMessage('Email sent successfully and marked as Not Spam!')
    
    setTimeout(() => {
      setSendStatus('idle')
      setStatusMessage('')
    }, 3000)
  }

  const markAsNotSpam = (emailId: string) => {
    setSentEmails(sentEmails.map(email => 
      email.id === emailId 
        ? { ...email, markedAsNotSpam: true }
        : email
    ))
  }

  return (
    <div className="min-h-screen bg-gray-50">
      <div className="max-w-7xl mx-auto px-4 py-8">
        <header className="mb-8">
          <h1 className="text-3xl font-bold text-gray-900 mb-2">Hotmail Mail Sender</h1>
          <p className="text-gray-600">Manage multiple Hotmail accounts and send emails with automatic spam classification</p>
        </header>

        <nav className="mb-6">
          <div className="flex space-x-1 bg-white p-1 rounded-lg shadow-sm">
            <button
              onClick={() => setActiveTab('dashboard')}
              className={`flex items-center space-x-2 px-4 py-2 rounded-md transition-colors ${
                activeTab === 'dashboard' ? 'bg-blue-500 text-white' : 'text-gray-600 hover:bg-gray-100'
              }`}
            >
              <Home className="w-4 h-4" />
              <span>Dashboard</span>
            </button>
            <button
              onClick={() => setActiveTab('compose')}
              className={`flex items-center space-x-2 px-4 py-2 rounded-md transition-colors ${
                activeTab === 'compose' ? 'bg-blue-500 text-white' : 'text-gray-600 hover:bg-gray-100'
              }`}
            >
              <Mail className="w-4 h-4" />
              <span>Compose</span>
            </button>
            <button
              onClick={() => setActiveTab('accounts')}
              className={`flex items-center space-x-2 px-4 py-2 rounded-md transition-colors ${
                activeTab === 'accounts' ? 'bg-blue-500 text-white' : 'text-gray-600 hover:bg-gray-100'
              }`}
            >
              <Users className="w-4 h-4" />
              <span>Accounts</span>
            </button>
          </div>
        </nav>

        {activeTab === 'dashboard' && (
          <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <Card>
              <CardHeader>
                <CardTitle>Account Overview</CardTitle>
                <CardDescription>Your configured Hotmail accounts</CardDescription>
              </CardHeader>
              <CardContent>
                <div className="space-y-3">
                  {accounts.map(account => (
                    <div key={account.id} className="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                      <div>
                        <p className="font-medium">{account.email}</p>
                        <p className="text-sm text-gray-600">{account.displayName}</p>
                      </div>
                      <div className="flex items-center space-x-2">
                        <div className={`w-2 h-2 rounded-full ${account.isActive ? 'bg-green-500' : 'bg-red-500'}`} />
                        <span className="text-sm text-gray-600">{account.isActive ? 'Active' : 'Inactive'}</span>
                      </div>
                    </div>
                  ))}
                </div>
              </CardContent>
            </Card>

            <Card>
              <CardHeader>
                <CardTitle>Recent Sent Emails</CardTitle>
                <CardDescription>Last 5 emails sent</CardDescription>
              </CardHeader>
              <CardContent>
                <div className="space-y-3">
                  {sentEmails.slice(0, 5).map(email => (
                    <div key={email.id} className="p-3 bg-gray-50 rounded-lg">
                      <div className="flex items-start justify-between">
                        <div>
                          <p className="font-medium text-sm">{email.subject}</p>
                          <p className="text-xs text-gray-600">From: {email.from}</p>
                          <p className="text-xs text-gray-600">To: {email.to.join(', ')}</p>
                        </div>
                        <div className="flex items-center space-x-1">
                          {email.markedAsNotSpam ? (
                            <CheckCircle className="w-4 h-4 text-green-500" />
                          ) : (
                            <AlertCircle className="w-4 h-4 text-yellow-500" />
                          )}
                        </div>
                      </div>
                    </div>
                  ))}
                  {sentEmails.length === 0 && (
                    <p className="text-center text-gray-500 py-8">No emails sent yet</p>
                  )}
                </div>
              </CardContent>
            </Card>
          </div>
        )}

        {activeTab === 'compose' && (
          <Card>
            <CardHeader>
              <CardTitle>Compose Email</CardTitle>
              <CardDescription>Send emails from your Hotmail accounts</CardDescription>
            </CardHeader>
            <CardContent>
              <div className="space-y-4">
                <div>
                  <Label htmlFor="account">From Account</Label>
                  <Select value={selectedAccount} onValueChange={setSelectedAccount}>
                    <SelectTrigger>
                      <SelectValue placeholder="Select account" />
                    </SelectTrigger>
                    <SelectContent>
                      {accounts.map(account => (
                        <SelectItem key={account.id} value={account.email}>
                          {account.email}
                        </SelectItem>
                      ))}
                    </SelectContent>
                  </Select>
                </div>

                <div>
                  <Label htmlFor="recipients">To (comma-separated emails)</Label>
                  <Input
                    id="recipients"
                    value={recipients}
                    onChange={(e) => setRecipients(e.target.value)}
                    placeholder="recipient1@example.com, recipient2@example.com"
                  />
                </div>

                <div>
                  <Label htmlFor="subject">Subject</Label>
                  <Input
                    id="subject"
                    value={subject}
                    onChange={(e) => setSubject(e.target.value)}
                    placeholder="Enter email subject"
                  />
                </div>

                <div>
                  <Label htmlFor="body">Message</Label>
                  <Textarea
                    id="body"
                    value={body}
                    onChange={(e) => setBody(e.target.value)}
                    placeholder="Enter your message here..."
                    rows={6}
                  />
                </div>
              </div>

              {statusMessage && (
                <div className={`mt-4 p-3 rounded-md flex items-center space-x-2 ${
                  sendStatus === 'success' ? 'bg-green-50 text-green-800' : 
                  sendStatus === 'error' ? 'bg-red-50 text-red-800' : 'bg-blue-50 text-blue-800'
                }`}>
                  {sendStatus === 'success' && <CheckCircle className="w-4 h-4" />}
                  {sendStatus === 'error' && <XCircle className="w-4 h-4" />}
                  <span>{statusMessage}</span>
                </div>
              )}
            </CardContent>
            <CardFooter>
              <Button 
                onClick={sendEmail} 
                disabled={isSending}
                className="w-full"
              >
                {isSending ? (
                  <>
                    <div className="w-4 h-4 border-2 border-white border-t-transparent rounded-full animate-spin mr-2" />
                    Sending...
                  </>
                ) : (
                  <>
                    <Send className="w-4 h-4 mr-2" />
                    Send Email & Mark as Not Spam
                  </>
                )}
              </Button>
            </CardFooter>
          </Card>
        )}

        {activeTab === 'accounts' && (
          <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <Card>
              <CardHeader>
                <CardTitle>Add New Account</CardTitle>
                <CardDescription>Add a new Hotmail account to send emails from</CardDescription>
              </CardHeader>
              <CardContent>
                <div className="space-y-4">
                  <div>
                    <Label htmlFor="email">Email Address</Label>
                    <Input
                      id="email"
                      type="email"
                      value={newAccountEmail}
                      onChange={(e) => setNewAccountEmail(e.target.value)}
                      placeholder="yourname@hotmail.com"
                    />
                  </div>
                  <div>
                    <Label htmlFor="password">Password</Label>
                    <Input
                      id="password"
                      type="password"
                      value={newAccountPassword}
                      onChange={(e) => setNewAccountPassword(e.target.value)}
                      placeholder="Enter your password"
                    />
                  </div>
                </div>
                {statusMessage && (
                  <div className="mt-4 p-3 bg-green-50 text-green-800 rounded-md">
                    {statusMessage}
                  </div>
                )}
              </CardContent>
              <CardFooter>
                <Button onClick={addAccount} className="w-full">
                  <Plus className="w-4 h-4 mr-2" />
                  Add Account
                </Button>
              </CardFooter>
            </Card>

            <Card>
              <CardHeader>
                <CardTitle>Manage Accounts</CardTitle>
                <CardDescription>View and remove configured accounts</CardDescription>
              </CardHeader>
              <CardContent>
                <div className="space-y-3">
                  {accounts.map(account => (
                    <div key={account.id} className="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                      <div>
                        <p className="font-medium">{account.email}</p>
                        <p className="text-sm text-gray-600">{account.displayName}</p>
                      </div>
                      <Button
                        variant="ghost"
                        size="sm"
                        onClick={() => removeAccount(account.id)}
                        className="text-red-600 hover:text-red-700"
                      >
                        <Trash2 className="w-4 h-4" />
                      </Button>
                    </div>
                  ))}
                </div>
              </CardContent>
            </Card>
          </div>
        )}
      </div>
    </div>
  )
